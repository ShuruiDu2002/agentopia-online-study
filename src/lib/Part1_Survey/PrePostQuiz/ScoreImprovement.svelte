<script lang="ts">
    import { onMount } from "svelte";
    import * as d3 from "d3";

    let container: HTMLDivElement;

    const preCols = ["Q26", "Q56", "Q57", "Q58", "Q59"];
    const postCols = ["Q68", "Q69", "Q70", "Q71", "Q72"];

    let preAvg = 0;
    let postAvg = 0;

    onMount(async () => {
        const raw = await d3.csv("/data/Survey.csv");
        const dataRows = raw.slice(2);

        const preTotals = dataRows.map((d: any) =>
            preCols.reduce((s, col) => s + (Number(d[col]) || 0), 0)
        );

        const postTotals = dataRows.map((d: any) =>
            postCols.reduce((s, col) => s + (Number(d[col]) || 0), 0)
        );

        preAvg = d3.mean(preTotals) || 0;
        postAvg = d3.mean(postTotals) || 0;

        drawChart([
            { label: "Pre Quiz", value: preAvg },
            { label: "Post Quiz", value: postAvg }
        ]);
    });

    function drawChart(data) {
        container.innerHTML = "";

        const width = 500;
        const height = 320;
        const margin = { top: 40, right: 20, bottom: 50, left: 60 };

        const svg = d3
            .select(container)
            .append("svg")
            .attr("width", width)
            .attr("height", height);

        const x = d3.scaleBand()
            .domain(data.map(d => d.label))
            .range([margin.left, width - margin.right])
            .padding(0.3);

        const y = d3.scaleLinear()
            .domain([0, 5])
            .range([height - margin.bottom, margin.top]);

        const colors = {
            "Pre Quiz": "#5a8bbd",
            "Post Quiz": "#e8a03d"
        };

        // Axes
        svg.append("g")
            .attr("transform", `translate(0,${height - margin.bottom})`)
            .call(d3.axisBottom(x));

        svg.append("g")
            .attr("transform", `translate(${margin.left},0)`)
            .call(d3.axisLeft(y));

        // Tooltip
        const tooltip = d3.select(container)
            .append("div")
            .attr("class", "tooltip")
            .style("opacity", 0);

        // Bars
        svg.selectAll("rect")
            .data(data)
            .enter()
            .append("rect")
            .attr("x", d => x(d.label))
            .attr("y", d => y(d.value))
            .attr("width", x.bandwidth())
            .attr("height", d => y(0) - y(d.value))
            .attr("rx", 3)
            .attr("fill", d => colors[d.label])
            .style("cursor", "pointer")
            .on("mouseenter", function (event, d) {
                const rect = container.getBoundingClientRect();

                d3.select(this).attr("opacity", 0.8);

                tooltip
                    .transition().duration(150)
                    .style("opacity", 1);

                tooltip
                    .html(`
                        <strong>${d.label}</strong><br>
                        Average Score: <strong>${d.value.toFixed(2)}</strong>
                    `)
                    .style("left", event.clientX - rect.left + 10 + "px")
                    .style("top", event.clientY - rect.top - 40 + "px");
            })
            .on("mousemove", function (event) {
                const rect = container.getBoundingClientRect();
                tooltip
                    .style("left", event.clientX - rect.left + 10 + "px")
                    .style("top", event.clientY - rect.top - 40 + "px");
            })
            .on("mouseleave", function () {
                d3.select(this).attr("opacity", 1);
                tooltip
                    .transition().duration(200)
                    .style("opacity", 0);
            });

        // Value labels
        svg.selectAll("text.value")
            .data(data)
            .enter()
            .append("text")
            .attr("class", "value")
            .attr("x", d => x(d.label) + x.bandwidth() / 2)
            .attr("y", d => y(d.value) - 10)
            .attr("text-anchor", "middle")
            .style("font-size", "14px")
            .text(d => d.value.toFixed(2));

        // Legend
        const legend = svg.append("g")
            .attr("transform", `translate(${width - 90}, ${margin.top - 40})`);

        const legendData = [
            { label: "Pre Quiz", color: "#5a8bbd" },
            { label: "Post Quiz", color: "#e8a03d" }
        ];

        const items = legend.selectAll(".legend-item")
            .data(legendData)
            .enter()
            .append("g")
            .attr("class", "legend-item")
            .attr("transform", (d, i) => `translate(0, ${i * 22})`);

        items.append("rect")
            .attr("width", 15)
            .attr("height", 15)
            .attr("fill", d => d.color)
            .attr("rx", 3);

        items.append("text")
            .attr("x", 22)
            .attr("y", 12)
            .style("font-size", "12px")
            .text(d => d.label);
    }
</script>

<div class="chart" bind:this={container}></div>

<style>
    .chart {
        display: flex;
        justify-content: center;
        margin-top: 20px;
        position: relative;
    }

    :global(.tooltip) {
        position: absolute;
        padding: 10px;
        font-size: 13px;
        background: white;
        border: 1px solid #ddd;
        border-radius: 6px;
        pointer-events: none;
        box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
        z-index: 999;
        transition: opacity 0.15s ease;
    }
</style>