<script lang="ts">
    import { onMount } from "svelte";
    import * as XLSX from "xlsx";
    import * as d3 from "d3";

    let container: HTMLDivElement;

    /*-----------------------------
        事件分类器（和全局一致）
    ------------------------------*/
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

    let stackedData = [];
    let levels = [];

    onMount(async () => {
        const f = await fetch("/data/LogData.xlsx");
        const buf = await f.arrayBuffer();
        const wb = XLSX.read(buf);

        const logs = wb.SheetNames.flatMap(name => {
            const sheet = wb.Sheets[name];
            const json = XLSX.utils.sheet_to_json(sheet, { defval: null });
            return json.map(r => ({
                participant: name,
                time: Number(r.time),
                log: String(r.log),
                type: classifyEvent(String(r.log)),
                level: String(r.level)
            }));
        });

        prepareData(logs);
        drawChart();
    });

    function prepareData(logs) {
        levels = Array.from(new Set(logs.map(d => d.level)));

        const grouped = d3.group(logs, d => d.level);

        stackedData = levels.map(level => {
            const rows = grouped.get(level) || [];
            const counts = d3.rollup(
                rows,
                v => v.length,
                d => d.type
            );

            const obj = { level };
            Object.keys(eventColors).forEach(k => {
                obj[k] = counts.get(k) || 0;
            });
            return obj;
        });
    }

    function drawChart() {
        container.innerHTML = "";

        const eventTypes = Object.keys(eventColors);

        const width = 900;
        const height = 450;
        const margin = { top: 30, right: 40, bottom: 50, left: 70 };

        const svg = d3.select(container)
            .append("svg")
            .attr("width", width)
            .attr("height", height);

        const x = d3.scaleBand()
            .domain(levels)
            .range([margin.left, width - margin.right])
            .padding(0.3);

        const y = d3.scaleLinear()
            .domain([
                0,
                d3.max(stackedData, d =>
                    eventTypes.reduce((sum, t) => sum + d[t], 0)
                )
            ])
            .nice()
            .range([height - margin.bottom, margin.top]);

        const stackGen = d3.stack()
            .keys(eventTypes);

        const stackedSeries = stackGen(stackedData);

        svg.append("g")
            .selectAll("g")
            .data(stackedSeries)
            .enter()
            .append("g")
            .attr("fill", d => eventColors[d.key])
            .selectAll("rect")
            .data(d => d)
            .enter()
            .append("rect")
            .attr("x", d => x(d.data.level))
            .attr("y", d => y(d[1]))
            .attr("height", d => y(d[0]) - y(d[1]))
            .attr("width", x.bandwidth());

        svg.append("g")
            .attr("transform", `translate(0,${height - margin.bottom})`)
            .call(d3.axisBottom(x));

        svg.append("g")
            .attr("transform", `translate(${margin.left},0)`)
            .call(d3.axisLeft(y));

        /* Legend */
        const legend = svg.append("g")
            .attr("transform", `translate(${width - 150}, ${margin.top})`);

        eventTypes.forEach((t, i) => {
            legend.append("rect")
                .attr("x", 0)
                .attr("y", i * 18)
                .attr("width", 12)
                .attr("height", 12)
                .attr("fill", eventColors[t]);

            legend.append("text")
                .attr("x", 18)
                .attr("y", i * 18 + 10)
                .style("font-size", "12px")
                .text(t);
        });
    }
</script>

<div bind:this={container}></div>