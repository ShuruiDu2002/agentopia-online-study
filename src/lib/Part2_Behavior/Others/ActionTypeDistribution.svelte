<script lang="ts">
    import { onMount } from "svelte";
    import * as XLSX from "xlsx";
    import * as d3 from "d3";

    let container: HTMLDivElement;

    /*------------- Event Classifier -------------*/
    function classifyEvent(log: string) {
        if (!log) return "other";
        log = log.toLowerCase();

        if (log.startsWith("strategy_selected")) return "strategy";
        if (log === "simulation_started") return "simulation";
        if (log.startsWith("report_clicked")) return "report";
        if (log === "agent_clicked") return "agent";
        if (log === "dataset_switched") return "dataset";
        if (log === "next_level_clicked") return "next";
        if (log.startsWith("scores")) return "score";

        return "other";
    }

    const eventColors = {
        strategy: "#4e79a7",
        simulation: "#59a14f",
        report: "#e15759",
        agent: "#f2cf5b",
        dataset: "#af7aa1",
        next: "#b0b0b0",
        score: "#cccccc",
        other: "#999999"
    };

    let levels: string[] = [];
    let levelData = {};

    onMount(async () => {
        const file = await fetch("/data/LogData.xlsx");
        const buffer = await file.arrayBuffer();
        const workbook = XLSX.read(buffer);

        const logs = workbook.SheetNames.flatMap(sheet => {
            return XLSX.utils.sheet_to_json(workbook.Sheets[sheet], { defval: null })
                .map(row => ({
                    time: Number(row.time),
                    log: String(row.log),
                    type: classifyEvent(String(row.log)),
                    level: String(row.level)
                }));
        });

        prepareData(logs);
        drawCharts();
    });

    function prepareData(logs) {
        levels = Array.from(new Set(logs.map(d => d.level)));

        const grouped = d3.group(logs, d => d.level);
        const eventTypes = Object.keys(eventColors);

        levels.forEach(level => {
            const rows = grouped.get(level) || [];
            const counts = d3.rollup(rows, v => v.length, d => d.type);

            const obj = {};
            eventTypes.forEach(t => (obj[t] = counts.get(t) || 0));

            levelData[level] = obj;
        });
    }

    function drawCharts() {
        container.innerHTML = "";
        const width = 280;
        const height = 280;
        const radius = 110;

        const eventTypes = Object.keys(eventColors);

        const pieGen = d3.pie<any>().value(d => d[1]).sort(null);
        const arcGen = d3.arc().innerRadius(55).outerRadius(radius);

        levels.forEach(level => {
            const svg = d3.select(container)
                .append("svg")
                .attr("width", width)
                .attr("height", height + 40)
                .style("margin", "20px");

            const g = svg.append("g")
                .attr("transform", `translate(${width / 2}, ${height / 2})`);

            const entries = Object.entries(levelData[level]);
            const total = d3.sum(entries, d => d[1]);

            const arcs = g.selectAll("path")
                .data(pieGen(entries))
                .enter()
                .append("path")
                .attr("d", arcGen)
                .attr("fill", d => eventColors[d.data[0]])
                .attr("stroke", "white")
                .attr("stroke-width", 2)
                .append("title")
                .text(d => `${d.data[0]}: ${((d.data[1] / total) * 100).toFixed(1)}%`);

            svg.append("text")
                .attr("x", width / 2)
                .attr("y", height + 25)
                .attr("text-anchor", "middle")
                .style("font-size", "16px")
                .text(level);
        });
    }
</script>

<div bind:this={container} class="grid"></div>

<style>
.grid {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}
</style>