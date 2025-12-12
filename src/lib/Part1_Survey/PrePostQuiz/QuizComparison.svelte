<script lang="ts">
    import { onMount } from "svelte";
    import * as d3 from "d3";

    let container: HTMLDivElement;

    const preCols = ["Q26", "Q56", "Q57", "Q58", "Q59"];
    const postCols = ["Q68", "Q69", "Q70", "Q71", "Q72"];

    onMount(async () => {
        const raw = await d3.csv("/data/Survey.csv");
        const dataRows = raw.slice(2);

        const preRates = preCols.map(col =>
            d3.mean(dataRows, (d: any) => Number(d[col]) || 0)
        );

        const postRates = postCols.map(col =>
            d3.mean(dataRows, (d: any) => Number(d[col]) || 0)
        );

        const questions = ["Q1", "Q2", "Q3", "Q4", "Q5"];

        const finalData = questions.map((q, i) => ({
            question: q,
            pre: preRates[i],
            post: postRates[i]
        }));

        drawChart(finalData);
    });

    function drawChart(data) {
        container.innerHTML = "";

        const width = 600;
        const height = 350;
        const margin = { top: 40, right: 30, bottom: 50, left: 60 };

        const svg = d3
            .select(container)
            .append("svg")
            .attr("width", width)
            .attr("height", height);

        const x0 = d3
            .scaleBand()
            .domain(data.map(d => d.question))
            .range([margin.left, width - margin.right])
            .padding(0.3);

        const x1 = d3
            .scaleBand()
            .domain(["pre", "post"])
            .range([0, x0.bandwidth()])
            .padding(0.1);

        const y = d3
            .scaleLinear()
            .domain([0, 1])
            .range([height - margin.bottom, margin.top]);

        svg.append("g")
            .attr("transform", `translate(0,${height - margin.bottom})`)
            .call(d3.axisBottom(x0))
            .selectAll("text")
            .style("font-size", "13px");

        svg.append("g")
            .attr("transform", `translate(${margin.left},0)`)
            .call(d3.axisLeft(y).ticks(5).tickFormat(d3.format(".0%")))
            .selectAll("text")
            .style("font-size", "12px");

        const tooltip = d3.select(container)
            .append("div")
            .attr("class", "tooltip")
            .style("opacity", 0);

        const groups = svg.append("g")
            .selectAll("g")
            .data(data)
            .enter()
            .append("g")
            .attr("transform", d => `translate(${x0(d.question)},0)`);

        groups.selectAll("rect")
            .data(d => ["pre", "post"].map(key => ({ 
                key, 
                value: d[key],
                question: d.question 
            })))
            .enter()
            .append("rect")
            .attr("x", d => x1(d.key))
            .attr("y", d => y(d.value))
            .attr("width", x1.bandwidth())
            .attr("height", d => y(0) - y(d.value))
            .attr("fill", d => d.key === "pre" ? "#5a8bbd" : "#e8a03d")
            .attr("rx", 2)
            .style("cursor", "pointer")
            .on("mouseenter", function(event, d) {
                const rect = container.getBoundingClientRect();
                
                d3.select(this).attr("opacity", 0.8);
                
                tooltip.transition().duration(200).style("opacity", 1);

                tooltip.html(`
                    <strong>${d.question}</strong><br/>
                    ${d.key === 'pre' ? 'Pre-Quiz' : 'Post-Quiz'}: <strong>${(d.value * 100).toFixed(1)}%</strong>
                `)
                .style("left", (event.clientX - rect.left + 10) + "px")
                .style("top", (event.clientY - rect.top - 40) + "px");
            })
            .on("mousemove", function(event) {
                const rect = container.getBoundingClientRect();
                tooltip
                    .style("left", (event.clientX - rect.left + 10) + "px")
                    .style("top", (event.clientY - rect.top - 40) + "px");
            })
            .on("mouseleave", function() {
                d3.select(this)
                    .attr("opacity", 1);

                tooltip.transition()
                    .duration(200)
                    .style("opacity", 0);
            });

        const legend = svg.append("g")
            .attr("transform", `translate(${width - 140}, ${margin.top - 20})`);

        const legendData = [
            { label: "Pre-Quiz", color: "#5a8bbd" },
            { label: "Post-Quiz", color: "#e8a03d" }
        ];

        const legendItems = legend.selectAll(".legend-item")
            .data(legendData)
            .enter()
            .append("g")
            .attr("class", "legend-item")
            .attr("transform", (d, i) => `translate(0, ${i * 22})`);

        legendItems.append("rect")
            .attr("width", 15)
            .attr("height", 15)
            .attr("rx", 2)
            .attr("fill", d => d.color);

        legendItems.append("text")
            .attr("x", 20)
            .attr("y", 12)
            .text(d => d.label)
            .style("font-size", "12px")
            .attr("fill", "#333");
    }
</script>

<div class="chart" bind:this={container}></div>

<style>
    .chart {
        width: 100%;
        display: flex;
        justify-content: center;
        position: relative;
        padding: 10px;
    }

    svg {
        display: block;
        margin: auto;
    }

    :global(.tooltip) {
        position: absolute;
        text-align: center;
        padding: 10px;
        font-size: 13px;
        background: white;
        border: 1px solid #ddd;
        border-radius: 6px;
        pointer-events: none;
        box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
        z-index: 1000;
    }
</style>