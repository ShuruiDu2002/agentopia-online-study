<script lang="ts">
    import { onMount } from "svelte";
    import * as XLSX from "xlsx";
    import * as d3 from "d3";

    let container: HTMLDivElement;

    let levelDurations = []; // { participant, level, duration }

    onMount(async () => {
        const f = await fetch("/data/LogData.xlsx");
        const buf = await f.arrayBuffer();
        const wb = XLSX.read(buf);

        const logs = wb.SheetNames.map(name => {
            const sheet = wb.Sheets[name];
            const json = XLSX.utils.sheet_to_json(sheet, { defval: null });
            return json.map(r => ({
                participant: name,
                time: Number(r.time),
                log: String(r.log),
                level: String(r.level)
            }));
        }).flat();

        computeDurations(logs);
        drawChart();
    });

    function computeDurations(logs) {
        const grouped = d3.group(logs, d => d.participant, d => d.level);

        grouped.forEach((levels, participant) => {
            levels.forEach((rows, level) => {
                rows.sort((a, b) => a.time - b.time);

                const start = rows[0].time;
                let end = rows[rows.length - 1].time;

                const next = rows.find(r => r.log === "next_level_clicked");
                if (next) end = next.time;

                levelDurations.push({
                    participant, level,
                    duration: end - start
                });
            });
        });
    }

    function drawChart() {
        container.innerHTML = "";

        const width = 800;
        const height = 400;
        const margin = { top: 20, right: 20, bottom: 40, left: 100 };

        const svg = d3.select(container)
            .append("svg")
            .attr("width", width)
            .attr("height", height);

        const levels = ["level1", "level2", "level3"];

        const means = levels.map(l => ({
            level: l,
            value: d3.mean(levelDurations.filter(d => d.level === l), d => d.duration)
        }));

        const x = d3.scaleBand()
            .domain(levels)
            .range([margin.left, width - margin.right])
            .padding(0.3);

        const y = d3.scaleLinear()
            .domain([0, d3.max(means, d => d.value)])
            .nice()
            .range([height - margin.bottom, margin.top]);

        svg.selectAll("rect")
            .data(means)
            .enter()
            .append("rect")
            .attr("x", d => x(d.level))
            .attr("y", d => y(d.value))
            .attr("width", x.bandwidth())
            .attr("height", d => y(0) - y(d.value))
            .attr("fill", "#4e79a7");

        svg.append("g")
            .attr("transform", `translate(0,${height - margin.bottom})`)
            .call(d3.axisBottom(x));

        svg.append("g")
            .attr("transform", `translate(${margin.left},0)`)
            .call(d3.axisLeft(y));
    }
</script>

<div bind:this={container}></div>

<style>
div {
    width: 100%;
}
</style>