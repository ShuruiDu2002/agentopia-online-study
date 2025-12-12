<script lang="ts">
    import { onMount } from "svelte";
    import * as XLSX from "xlsx";
    import * as d3 from "d3";

    let container: HTMLDivElement;

    let data = [];
    let trend = [];

    // Rolling window (seconds)
    const WINDOW = 30;

    onMount(async () => {
        const file = await fetch("/data/LogData.xlsx");
        const arrayBuffer = await file.arrayBuffer();
        const workbook = XLSX.read(arrayBuffer);

        data = workbook.SheetNames.map(sheet => {
            const json = XLSX.utils.sheet_to_json(workbook.Sheets[sheet], { defval: null });

            return json.map(row => ({
                participant: sheet,
                time: Number(row.time),
                log: String(row.log || "")
            }));
        }).flat();

        trend = computeTrend();
        draw();
    });

    function computeTrend() {
        const byUser = d3.group(data, d => d.participant);

        let records = [];

        byUser.forEach((rows, user) => {
            rows.sort((a, b) => a.time - b.time);

            const maxTime = d3.max(rows, d => d.time);

            for (let t = 0; t <= maxTime; t += WINDOW) {
                const count = rows.filter(d => d.time >= t && d.time < t + WINDOW).length;
                records.push({ t, count, user });
            }
        });

        // aggregate mean trend
        const grouped = d3.groups(records, d => d.t);

        return grouped.map(([t, rows]) => ({
            t,
            mean: d3.mean(rows, d => d.count),
            sd: d3.deviation(rows, d => d.count)
        }));
    }

    function draw() {
        container.innerHTML = "";

        const width = 900;
        const height = 400;
        const margin = { top: 30, right: 50, bottom: 40, left: 60 };

        const svg = d3
            .select(container)
            .append("svg")
            .attr("width", width)
            .attr("height", height);

        const x = d3
            .scaleLinear()
            .domain(d3.extent(trend, d => d.t))
            .range([margin.left, width - margin.right]);

        const y = d3
            .scaleLinear()
            .domain([0, d3.max(trend, d => d.mean + d.sd)])
            .nice()
            .range([height - margin.bottom, margin.top]);

        // area (mean ± sd)
        const area = d3
            .area()
            .x(d => x(d.t))
            .y0(d => y(d.mean - (d.sd ?? 0)))
            .y1(d => y(d.mean + (d.sd ?? 0)));

        svg.append("path")
            .datum(trend)
            .attr("d", area)
            .attr("fill", "#9ab6ff55");

        // line
        const line = d3
            .line()
            .x(d => x(d.t))
            .y(d => y(d.mean));

        svg.append("path")
            .datum(trend)
            .attr("d", line)
            .attr("stroke", "#3258e8")
            .attr("stroke-width", 3)
            .attr("fill", "none");

        // axes
        svg.append("g")
            .attr("transform", `translate(0,${height - margin.bottom})`)
            .call(d3.axisBottom(x).ticks(10));

        svg.append("g")
            .attr("transform", `translate(${margin.left},0)`)
            .call(d3.axisLeft(y));
    }
</script>

<div bind:this={container}></div>
