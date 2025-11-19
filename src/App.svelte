<script>
  import { data } from './data.js';
  import { Plot, Line, BrushX, Frame, RectX } from 'svelteplot';
  import { continents, countries } from 'countries-list';

  // function to get continent from country name
  function getContinent(countryName) {
    if (!countryName) {
      return null;
    }
    
    // try to find the country
    const countryCode = Object.entries(countries).find(([code, country]) => 
      country.name.toLowerCase() === countryName.toLowerCase() ||
      countryName.toLowerCase().includes(country.name.toLowerCase()) ||
      country.name.toLowerCase().includes(countryName.toLowerCase())
    )?.[0];
    return countries[countryCode]?.continent;
  }

  let selectedContinent = $state('All');

  // aggregate data by year
  function aggregateByYear(raw, continent = 'All') {
    const byYear = new Map();
    
    // loop through all data
    raw.forEach(d => {
      if (!d.Year) {
        return;
      }
      
      // check if we need to filter by continent
      if (continent !== 'All') {
        const dataContinent = getContinent(d.Delegation);
        if (dataContinent !== continent) {
          return;
        }
      }
      
      if (!byYear.has(d.Year)) {
        byYear.set(d.Year, { year: d.Year, total: 0, female: 0 });
      }
      const obj = byYear.get(d.Year);
      obj.total += Number(d.Attendee_Count || 0);
      obj.female += Number(d.Female || 0);
    });
    
    // convert to array and add calculated fields
    const result = Array.from(byYear.values())
      .map(d => {
        const other = d.total - d.female;
        const femaleRatio = d.total > 0 ? d.female / d.total : 0;
        return { ...d, other: other, femaleRatio: femaleRatio };
      })
      .sort((a, b) => a.year - b.year);
    
    return result;
  }

  // create waffle cells
  function createCells(year, cols, scale) {
    const cells = [];
    
    // calculate how many cells for each gender
    const femaleCount = Math.round(year.female / scale);
    const otherCount = Math.round(year.other / scale);
    
    // add female cells
    for (let i = 0; i < femaleCount; i++) {
      cells.push('Female');
    }
    
    // add male cells
    for (let i = 0; i < otherCount; i++) {
      cells.push('Other');
    }
    
    // map to grid positions
    const gridCells = cells.map((cat, i) => ({
      col: i % cols,
      row: Math.floor(i / cols),
      category: cat
    }));
    
    return gridCells;
  }

  let cols = $state(10);
  let size = $state(10);
  let gap = $state(2);
  let scale = $state(100);
  
  const years = $derived(aggregateByYear(data, selectedContinent));
  
  let showHint = $state(true);
  
  // hide hint after 5 seconds
  setTimeout(() => {
    showHint = false;
  }, 8000);

  let brush = $state({
    enabled: true,
    x1: 2010,
    x2: 2020
  });

  // filter years by brush selection
  const filteredYears = $derived(
    brush.enabled
      ? years.filter(y => y.year >= brush.x1 && y.year <= brush.x2)
      : years
  );

  // create layouts for each year
  const layouts = $derived(filteredYears.map(y => { 
    const cellsForYear = createCells(y, cols, scale);
    const totalCells = Math.round(y.total / scale);
    const numberOfRows = Math.ceil(totalCells / cols);
    
    return {
      year: y.year, 
      cells: cellsForYear,
      rows: numberOfRows
    };
  }));
  
  const maxRows = $derived(Math.max(...layouts.map(l => l.rows)));
  const width = $derived(layouts.length * cols * (size + gap) + 100);
  const height = $derived(maxRows * (size + gap) + 100);
</script>



<main>
  <section class="detail">
    <div class="header">
      <div>
        <h1>COP Attendance Gender Ratio (1995-2024)</h1>
        <p class="subtitle">
          Female participation trends across UN Climate Conferences and Continents. 
          1 block = <input id="scale" type="number" bind:value={scale} min="1" max="100" class="scale-input" /> attendees
        </p>
      </div>
      
      <div class="filter-container">
        <label for="continent">Filter by Continent:</label>
        <select id="continent" bind:value={selectedContinent}>
          <option value="All">All Continents</option>
          <option value="AF">Africa</option>
          <option value="AS">Asia</option>
          <option value="EU">Europe</option>
          <option value="NA">North America</option>
          <option value="SA">South America</option>
          <option value="OC">Oceania</option>
        </select>
      </div>
    </div>

 
    {#if showHint}
      <div class="brush-hint">
        <svg width="60" height="20" viewBox="0 0 60 20" class="hint-arrows">
          <path d="M 10 10 L 0 10" stroke="#ff8c00" stroke-width="2" fill="none" />
          <path d="M 0 10 L 5 7 M 0 10 L 5 13" stroke="#ff8c00" stroke-width="2" fill="none" />
        </svg>
        <span>Drag line to select year range</span>
        <svg width="60" height="20" viewBox="0 0 60 20" class="hint-arrows">
          <path d="M 50 10 L 60 10" stroke="#ff8c00" stroke-width="2" fill="none" />
          <path d="M 60 10 L 55 7 M 60 10 L 55 13" stroke="#ff8c00" stroke-width="2" fill="none" />
        </svg>
      </div>
    {/if}

    <div class="plot-container">
      <Plot
        height={200}
        x={{ label: '', tickFormat: d => d.toString() }}
        y={{ label: '', domain: [0, 0.5] }}
        marginBottom={30}
        marginTop={5}
        marginLeft={60}
        marginRight={40}>
        <Frame opacity={0} />
        <Line
          data={years}
          x="year"
          y="femaleRatio"
          opacity={0.5}
          stroke="#ff8c00"
          strokeWidth={2} />
        {#if brush.enabled}
          <RectX
            {...brush}
            fill="steelblue"
            opacity={0} />
          <Line 
            data={filteredYears} 
            x="year" 
            y="femaleRatio"
            stroke="#ff8c00"
            strokeWidth={3} />
        {/if}
        <BrushX
          bind:brush
          stroke={false}
          constrainToDomain />
      </Plot>
    </div>

    <div class="waffle-container">
      <svg {width} {height} viewBox="-50 0 {width + 50} {height}">
        {#each layouts as layout, i}
          <g transform="translate({40 + i * cols * (size + gap)}, 30)">
            {#each layout.cells as cell}
              <rect
                x={cell.col * (size + gap)}
                y={cell.row * (size + gap)}
                width={size}
                height={size}
                fill={cell.category === 'Female' ? '#ff8c00' : '#4169e1'}
                stroke="#fff"
                stroke-width="0.5"
              />
            {/each}
            <text 
              x={cols * (size + gap) / 2} 
              y={maxRows * (size + gap) + 20} 
              class="year-label">
              {layout.year}
            </text>
          </g>
        {/each}
        
        <g transform="translate(-30, 45)" class="legend">
          <text class="legend-title" y="-5">Legend:</text>
          <rect y="5" width="14" height="14" fill="#ff8c00" stroke="#333" stroke-width="0.5" />
          <text x="20" y="16" class="legend-text">Female</text>
          <rect y="25" width="14" height="14" fill="#4169e1" stroke="#333" stroke-width="0.5" />
          <text x="20" y="36" class="legend-text">Male</text>
        </g>
      </svg>
    </div>

    <div class="interpretation">
      <p>
        The visualization shows female participation trends at UN Climate Conferences (COP) from 1995 to 2024. 
        The line chart displays the female ratio over time, revealing gradual improvements in gender representation. 
        The waffle chart provides a detailed view of the selected years, where each block represents attendees 
        (orange for female, blue for male). By filtering by continent, regional patterns in gender participation become visible, 
        showing variations in how different regions have progressed toward gender balance in climate negotiations.
      </p>
    </div>
  </section>
</main>

<style>
  main {
    max-width: 1400px;
    margin: 0 auto;
    padding: 2rem;
    font-family: 'Inter', sans-serif;
  }

  h1 {
    font-size: 2rem;
    margin: 0;
    color: #333;
    border-bottom: 2px solid rgba(255, 140, 0, 0.3);
    padding-bottom: 0.1rem;
  }

  section {
    background: #f9f9f9;
    padding: 1.5rem 1.5rem 0.5rem;
    border-radius: 8px;
  }

  .header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 2rem;
  }

  .filter-container {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .filter-container label {
    font-weight: 600;
    color: rgba(0, 0, 0, 0.7);
  }

  .filter-container select {
    padding: 0.5rem;
    border-radius: 4px;
    border: 1px solid rgba(204, 204, 204, 0.5);
    margin-left: 1rem;
  }

  .brush-hint {
    display: flex;
    justify-content: center;
    color: #ff8c00;
    font-size: 0.9rem;
    font-weight: 600;
    animation: fadeInOut 8s ease-in-out forwards;
  }

  .hint-arrows {
    animation: slideInOut 1.5s ease-in-out infinite;
  }

  @keyframes fadeInOut {
    0% { opacity: 0; }
    20% { opacity: 0.9; }
    80% { opacity: 0.9; }
    100% { opacity: 0; }
  }

  @keyframes slideInOut {
    0%, 100% { transform: translateX(0); }
    50% { transform: translateX(5px); }
  }

  .plot-container {
    touch-action: none;
    margin-bottom: -20px;
  }

  .subtitle {
    font-size: 0.9rem;
    color: #777;
    font-style: italic;
  }

  .scale-input {
    width: 40px;
    padding: 0.1rem;
    border-radius: 4px;
    border: 1px solid rgba(204, 204, 204, 0.5);
    font-size: 0.9rem;
    color: #777;
    text-align: center;
  }

  .waffle-container {
    overflow-x: auto;
    padding: 1rem 1rem 0.25rem;
  }

  .interpretation {
    margin-top: 2rem;
    padding: 1.5rem;
    background: #fff;
    border-radius: 4px;
    border-left: 4px solid rgba(255, 140, 0, 0.3);
  }

  .interpretation p {
    margin: 0;
    line-height: 1.6;
    color: #555;
  }

  .year-label {
    font-size: 12px;
    text-anchor: middle;
    font-weight: 600;
    fill: #5a5a5a;
  }

  .legend-title {
    font-size: 13px;
    font-weight: 600;
    fill: #5a5a5a;
  }

  .legend-text {
    font-size: 12px;
    fill: #5a5a5a;
  }
</style>