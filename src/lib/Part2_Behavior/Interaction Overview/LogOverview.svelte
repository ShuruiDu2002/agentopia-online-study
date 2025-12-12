<script lang="ts">
    import { onMount } from "svelte";
    import * as XLSX from "xlsx";
    import * as d3 from "d3";

    let sheets = [];
    let selectedSheet = null;
    let previewData = [];
    let container: HTMLDivElement;

    // Summary stats
    let totalSheets = 0;
    let totalRows = 0;
    let avgRows = 0;
    let maxRows = 0;

    onMount(async () => {
        const raw = await fetch("/data/LogData.xlsx");
        const buf = await raw.arrayBuffer();
        const wb = XLSX.read(buf);

        sheets = wb.SheetNames.map(name => {
            const sheet = wb.Sheets[name];
            const json = XLSX.utils.sheet_to_json(sheet, { defval: null });

            return {
                name,
                rows: json.length,
                cols: json.length > 0 ? Object.keys(json[0]).length : 0,
                fields: json.length > 0 ? Object.keys(json[0]) : [],
                data: json
            };
        });

        // Compute summary
        totalSheets = sheets.length;
        totalRows = sheets.reduce((a, b) => a + b.rows, 0);
        avgRows = Math.round(totalRows / totalSheets);
        maxRows = Math.max(...sheets.map(s => s.rows));

        selectedSheet = sheets[0];
        previewData = selectedSheet.data.slice(0, 8);

        drawBarChart();
    });

    function drawBarChart() {
        container.innerHTML = "";

        const width = 800;
        const height = sheets.length * 40 + 60;
        const margin = { top: 20, right: 20, bottom: 40, left: 220 };

        const svg = d3.select(container)
            .append("svg")
            .attr("width", width)
            .attr("height", height);

        const x = d3.scaleLinear()
            .domain([0, maxRows])
            .range([margin.left, width - margin.right]);

        const y = d3.scaleBand()
            .domain(sheets.map(s => s.name))
            .range([margin.top, height - margin.bottom])
            .padding(0.25);

        // Bars
        svg.selectAll("rect")
            .data(sheets)
            .enter()
            .append("rect")
            .attr("x", x(0))
            .attr("y", d => y(d.name))
            .attr("width", d => x(d.rows) - x(0))
            .attr("height", y.bandwidth())
            .attr("fill", "#4e79a7")
            .style("cursor", "pointer")
            .on("click", (event, d) => {
                selectedSheet = d;
                previewData = d.data.slice(0, 8);
                
                const select = document.querySelector('select');
                const index = sheets.indexOf(d);
                if (select) select.selectedIndex = index;
            })

        // Y labels
        svg.append("g")
            .attr("transform", `translate(${margin.left},0)`)
            .call(d3.axisLeft(y));
        
        // X axis
        svg.append("g")
            .attr("transform", `translate(0,${margin.top})`)
            .call(d3.axisTop(x));
    }
</script>

<!-- ================= SUMMARY CARDS ================= -->
<div class="summary-grid">
    <div class="summary-card">
        <h3>{totalSheets}</h3>
        <span>Sheets</span>
    </div>

    <div class="summary-card">
        <h3>{totalRows}</h3>
        <span>Total Rows</span>
    </div>

    <div class="summary-card">
        <h3>{avgRows}</h3>
        <span>Average Rows</span>
    </div>

    <div class="summary-card">
        <h3>{maxRows}</h3>
        <span>Max Rows in a Sheet</span>
    </div>
</div>

<!-- ================= BAR CHART ================= -->
<div class="chart-card">
    <h3> Row Count per Sheet</h3>
    <div bind:this={container}></div>
</div>

<!-- ================= SHEET SELECTOR ================= -->
<div class="selector-card">
    <label>Choose Sheet:</label>
    <select bind:value={selectedSheet} on:change={() => previewData = selectedSheet.data.slice(0, 8)}>
        {#each sheets as s}
            <option value={s}>{s.name}</option>
        {/each}
    </select>

    <h3>{selectedSheet?.name}</h3>
    <p><strong>{selectedSheet?.rows}</strong> rows • <strong>{selectedSheet?.cols}</strong> columns</p>
</div>

<!-- ================= PREVIEW TABLE ================= -->
<div class="table-wrapper">
    <table>
        <thead>
            <tr>
                {#each selectedSheet?.fields as f}
                    <th>{f}</th>
                {/each}
            </tr>
        </thead>
        <tbody>
            {#each previewData as row}
                <tr>
                    {#each selectedSheet?.fields as f}
                        <td>{row[f]}</td>
                    {/each}
                </tr>
            {/each}
        </tbody>
    </table>
</div>

<style>
    .title { font-size: 28px; margin-bottom: 6px; }
    .desc { color:#666; margin-bottom:20px; }

    .summary-grid { 
        display:grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 16px;
    }

    .summary-card {
        background:white;
        padding:16px;
        border-radius:12px;
        box-shadow:0 4px 12px rgba(0,0,0,0.08);
        text-align:center;
    }
    .summary-card h3 { font-size:24px; margin:0; }

    .chart-card, .selector-card {
        background:white;
        padding:20px;
        border-radius:12px;
        margin-top:20px;
        box-shadow:0 4px 12px rgba(0,0,0,0.08);
    }

    .table-wrapper {
        overflow-x: auto;
        margin-top: 10px;
        background:white;
        padding:16px;
        border-radius:12px;
        box-shadow:0 4px 12px rgba(0,0,0,0.08);
    }

    table {
        width:100%;
        border-collapse: collapse;
        font-size: 14px;
    }

    th {
        text-align:left;
        padding:8px;
        background:#f0f0f0;
        font-weight:600;
    }

    td {
        padding:8px;
        border-top:1px solid #eee;
    }
</style>