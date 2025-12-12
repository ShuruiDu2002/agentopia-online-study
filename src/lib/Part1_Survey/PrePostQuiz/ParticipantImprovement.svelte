<script lang="ts">
    import { onMount } from "svelte";
    import * as d3 from "d3";

    let container: HTMLDivElement;
    let detailContainer: HTMLDivElement;

    const preCols = ["Q26", "Q56", "Q57", "Q58", "Q59"];
    const postCols = ["Q68", "Q69", "Q70", "Q71", "Q72"];

    let data = [];
    let selectedName = "";
    let selected = null;

    onMount(async () => {
        const raw = await d3.csv("/data/Survey.csv");
        const rows = raw.slice(2);

        data = rows.map(r => {
            const pre = preCols.map(c => Number(r[c]) || 0);
            const post = postCols.map(c => Number(r[c]) || 0);

            return {
                name: r["Q89"] || "Unknown",
                preScore: d3.sum(pre),
                postScore: d3.sum(post),
                preDetail: pre,
                postDetail: post,
                change: d3.sum(post) - d3.sum(pre)
            };
        });

        selected = data[0];
        selectedName = selected.name;

        drawSlope();
        drawDetail();
    });

    function choosePerson() {
        const person = data.find(d => d.name === selectedName);
        if (person) {
            selected = person;
            drawSlope();
            drawDetail();
        }
    }

    function selectPersonByClick(p) {
        selected = p;
        selectedName = p.name;
        drawSlope();
        drawDetail();
    }

    function drawSlope() {
        container.innerHTML = "";

        const width = 700;
        const height = 400;
        const margin = { top: 40, right: 40, bottom: 60, left: 60 };

        const svg = d3.select(container)
            .append("svg")
            .attr("width", "100%")
            .attr("height", height)
            .attr("viewBox", "0 0 " + width + " " + height);

        const x = d3.scalePoint()
            .domain(["Pre-test", "Post-test"])
            .range([margin.left + 50, width - margin.right - 50]);

        const y = d3.scaleLinear()
            .domain([0, 5])
            .range([height - margin.bottom, margin.top]);

        // Grid lines
        svg.append("g")
            .attr("class", "grid")
            .attr("transform", "translate(" + margin.left + ",0)")
            .call(d3.axisLeft(y).ticks(5).tickSize(-(width - margin.left - margin.right)).tickFormat(""))
            .call(g => g.selectAll(".tick line").attr("stroke", "#e0e0e0"));

        // X axis
        svg.append("g")
            .attr("transform", "translate(0," + (height - margin.bottom) + ")")
            .call(d3.axisBottom(x))
            .call(g => {
                g.selectAll("text").attr("font-size", 14).attr("font-weight", "500");
                g.select(".domain").attr("stroke", "#999");
            });

        // Y axis
        svg.append("g")
            .attr("transform", "translate(" + margin.left + ",0)")
            .call(d3.axisLeft(y).ticks(5))
            .call(g => {
                g.selectAll("text").attr("font-size", 12);
                g.select(".domain").attr("stroke", "#999");
            });

        // Y axis label
        svg.append("text")
            .attr("transform", "rotate(-90)")
            .attr("x", -(height / 2))
            .attr("y", 15)
            .attr("text-anchor", "middle")
            .attr("font-size", 13)
            .attr("fill", "#666")
            .text("Score");

        // Lines
        const lineGroup = svg.append("g");

        lineGroup.selectAll("line")
            .data(data)
            .enter()
            .append("line")
            .attr("x1", x("Pre-test"))
            .attr("y1", d => y(d.preScore))
            .attr("x2", x("Post-test"))
            .attr("y2", d => y(d.postScore))
            .attr("stroke", d => {
                if (d === selected) return "#e74c3c";
                return d.change > 0 ? "#95d5b2" : "#d4a5a5";
            })
            .attr("stroke-width", d => d === selected ? 3 : 1.5)
            .attr("opacity", d => d === selected ? 1 : 0.4)
            .style("cursor", "pointer")
            .on("click", (_, d) => selectPersonByClick(d))
            .on("mouseover", function(event, d) {
                if (d !== selected) {
                    d3.select(this).attr("opacity", 0.8).attr("stroke-width", 2);
                }
            })
            .on("mouseout", function(event, d) {
                if (d !== selected) {
                    d3.select(this).attr("opacity", 0.4).attr("stroke-width", 1.5);
                }
            });

        // Pre dots
        svg.selectAll(".dot-pre")
            .data(data)
            .enter()
            .append("circle")
            .attr("cx", x("Pre-test"))
            .attr("cy", d => y(d.preScore))
            .attr("r", d => d === selected ? 7 : 5)
            .attr("fill", d => d === selected ? "#e74c3c" : "#5a8bbd")
            .attr("stroke", "white")
            .attr("stroke-width", 2)
            .style("cursor", "pointer")
            .on("click", (_, d) => selectPersonByClick(d));

        // Post dots
        svg.selectAll(".dot-post")
            .data(data)
            .enter()
            .append("circle")
            .attr("cx", x("Post-test"))
            .attr("cy", d => y(d.postScore))
            .attr("r", d => d === selected ? 7 : 5)
            .attr("fill", d => d === selected ? "#e74c3c" : "#e8a03d")
            .attr("stroke", "white")
            .attr("stroke-width", 2)
            .style("cursor", "pointer")
            .on("click", (_, d) => selectPersonByClick(d));

        // Title
        svg.append("text")
            .attr("x", width / 2)
            .attr("y", 20)
            .attr("text-anchor", "middle")
            .attr("font-size", 16)
            .attr("font-weight", "600")
            .attr("fill", "#333")
            .text("Pre/Post Test Score Comparison");
    }

    function drawDetail() {
        detailContainer.innerHTML = "";

        const width = 600;
        const height = 280;
        const margin = { top: 30, right: 30, bottom: 50, left: 60 };

        const svg = d3.select(detailContainer)
            .append("svg")
            .attr("width", "100%")
            .attr("height", height)
            .attr("viewBox", "0 0 " + width + " " + height);

        if (!selected) return;

        const x = d3.scaleBand()
            .domain(["Q1", "Q2", "Q3", "Q4", "Q5"])
            .range([margin.left, width - margin.right])
            .padding(0.25);

        const y = d3.scaleLinear()
            .domain([0, 1])
            .range([height - margin.bottom, margin.top]);

        // Grid
        svg.append("g")
            .attr("class", "grid")
            .attr("transform", "translate(" + margin.left + ",0)")
            .call(d3.axisLeft(y).ticks(5).tickSize(-(width - margin.left - margin.right)).tickFormat(""))
            .call(g => g.selectAll(".tick line").attr("stroke", "#e0e0e0"));

        // X axis
        svg.append("g")
            .attr("transform", "translate(0," + (height - margin.bottom) + ")")
            .call(d3.axisBottom(x))
            .call(g => g.selectAll("text").attr("font-size", 13));

        // Y axis
        svg.append("g")
            .attr("transform", "translate(" + margin.left + ",0)")
            .call(d3.axisLeft(y).ticks(5).tickFormat(d3.format(".0%")))
            .call(g => g.selectAll("text").attr("font-size", 12));

        // Y label
        svg.append("text")
            .attr("transform", "rotate(-90)")
            .attr("x", -(height / 2))
            .attr("y", 15)
            .attr("text-anchor", "middle")
            .attr("font-size", 13)
            .attr("fill", "#666")
            .text("Correctness");

        const barWidth = x.bandwidth() / 2 - 2;

        // Pre bars
        svg.selectAll(".pre")
            .data(selected.preDetail)
            .enter()
            .append("rect")
            .attr("x", (_, i) => x("Q" + (i + 1)) + 2)
            .attr("y", d => y(d))
            .attr("width", barWidth)
            .attr("height", d => y(0) - y(d))
            .attr("fill", "#5a8bbd")
            .attr("rx", 2);

        // Post bars
        svg.selectAll(".post")
            .data(selected.postDetail)
            .enter()
            .append("rect")
            .attr("x", (_, i) => x("Q" + (i + 1)) + barWidth + 4)
            .attr("y", d => y(d))
            .attr("width", barWidth)
            .attr("height", d => y(0) - y(d))
            .attr("fill", "#e8a03d")
            .attr("rx", 2);

        // Legend
        const legend = svg.append("g")
            .attr("transform", "translate(" + (width - 120) + ",20)");

        legend.append("rect")
            .attr("x", 0)
            .attr("y", 0)
            .attr("width", 15)
            .attr("height", 15)
            .attr("fill", "#5a8bbd")
            .attr("rx", 2);

        legend.append("text")
            .attr("x", 20)
            .attr("y", 12)
            .attr("font-size", 12)
            .text("Pre-test");

        legend.append("rect")
            .attr("x", 0)
            .attr("y", 22)
            .attr("width", 15)
            .attr("height", 15)
            .attr("fill", "#e8a03d")
            .attr("rx", 2);

        legend.append("text")
            .attr("x", 20)
            .attr("y", 34)
            .attr("font-size", 12)
            .text("Post-test");
    }
</script>

<div class="wrapper">
    <h3>Interactive Quiz Score Explorer</h3>
    <p class="desc">Select a participant to view their detailed performance on each question</p>

    <div class="select-row">
        <label>Select Participant:</label>
        <select bind:value={selectedName} on:change={choosePerson}>
            {#each data as d}
                <option value={d.name}>{d.name}</option>
            {/each}
        </select>
    </div>

    <div class="chart-card">
        <div bind:this={container}></div>
    </div>

    {#if selected}
    <div class="detail-card">
        <h4>{selected.name}'s Question-by-Question Performance</h4>
        <div class="score-summary">
            <span>Pre-test: <strong>{selected.preScore}/5</strong></span>
            <span>Post-test: <strong>{selected.postScore}/5</strong></span>
            <span class={selected.change > 0 ? 'positive' : selected.change < 0 ? 'negative' : 'neutral'}>
                Change: <strong>{selected.change > 0 ? '+' : ''}{selected.change}</strong>
            </span>
        </div>
        <div bind:this={detailContainer}></div>
    </div>
    {/if}
</div>

<style>
    .wrapper {
        padding: 20px;
        max-width: 900px;
        margin: 0 auto;
    }

    h3 {
        margin-bottom: 8px;
        font-size: 18px;
        font-weight: 600;
        color: #333;
    }

    .desc {
        color: #666;
        font-size: 14px;
        margin-bottom: 20px;
    }

    .select-row {
        display: flex;
        align-items: center;
        gap: 12px;
        margin-bottom: 20px;
    }

    label {
        font-size: 14px;
        font-weight: 500;
        color: #555;
    }

    select {
        padding: 8px 12px;
        border-radius: 6px;
        border: 1px solid #ddd;
        font-size: 14px;
        background: white;
        cursor: pointer;
        min-width: 200px;
    }

    select:focus {
        outline: none;
        border-color: #5a8bbd;
    }

    .chart-card {
        background: white;
        padding: 20px;
        border-radius: 8px;
        box-shadow: 0 2px 8px rgba(0,0,0,0.08);
        margin-bottom: 20px;
    }

    .detail-card {
        background: white;
        padding: 20px;
        border-radius: 8px;
        box-shadow: 0 2px 8px rgba(0,0,0,0.08);
    }

    .detail-card h4 {
        margin: 0 0 12px 0;
        font-size: 16px;
        font-weight: 600;
        color: #333;
    }

    .score-summary {
        display: flex;
        gap: 20px;
        margin-bottom: 16px;
        padding: 12px;
        background: #f8f9fa;
        border-radius: 6px;
        font-size: 14px;
    }

    .score-summary strong {
        font-weight: 600;
    }

    .score-summary .positive {
        color: #2d6a4f;
    }

    .score-summary .negative {
        color: #c1121f;
    }

    .score-summary .neutral {
        color: #666;
    }
</style>