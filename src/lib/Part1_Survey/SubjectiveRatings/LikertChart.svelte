<script lang="ts">
    import { onMount } from "svelte";
    import * as d3 from "d3";

    let container: HTMLDivElement;
    let tooltip: HTMLDivElement;

    const questions = [
        "Q1. Understand AI hallucinations",
        "Q2. Understand multi-agent collaboration",
        "Q3. Detect & handle misleading info",
        "Q4. Newsroom metaphor clarified collaboration",
        "Q5. Scoring & feedback were clear",
        "Q6. Difficulty levels improved understanding",
        "Q7. Interface intuitive & easy",
        "Q8. Game enjoyable & engaging",
        "Q9. Game motivated strategy exploration"
    ];

    const sections = [
        "Section 1: Learning Outcomes",
        "Section 1: Learning Outcomes",
        "Section 1: Learning Outcomes",
        "Section 2: Game Features & Interaction",
        "Section 2: Game Features & Interaction",
        "Section 2: Game Features & Interaction",
        "Section 3: Usability & Engagement",
        "Section 3: Usability & Engagement",
        "Section 3: Usability & Engagement"
    ];

    const cols = [
        "Q79_1","Q79_2","Q79_3",
        "Q87_1","Q87_2","Q87_3",
        "Q88_1","Q88_2","Q88_3"
    ];

    const ratingLabels = {
        1: "Strongly Disagree",
        2: "Disagree",
        3: "Somewhat Disagree",
        4: "Neutral",
        5: "Somewhat Agree",
        6: "Agree",
        7: "Strongly Agree"
    };

    let chartData = [];

    onMount(async () => {
        const raw = await d3.csv("/data/Survey.csv");
        const rows = raw.slice(2);

        chartData = cols.map((col, i) => {
            const vals = rows.map(r => (Number(r[col]) || 0) - 1);

            const counts = d3.range(1, 8).map(v =>
                vals.filter(x => x === v).length
            );

            return {
                question: questions[i],
                section: sections[i],
                counts,
                total: vals.length,
                avg: d3.mean(vals)
            };
        });

        drawChart();
    });

    function drawChart() {
        container.innerHTML = "";

        const width = 1400;
        const height = chartData.length * 70 + 200;
        const margin = { top: 80, right: 120, bottom: 100, left: 350 };

        const svg = d3.select(container)
            .append("svg")
            .attr("width", "100%")
            .attr("height", height)
            .attr("viewBox", `0 0 ${width} ${height}`)
            .attr("preserveAspectRatio", "xMidYMid meet");

        const maxCount = d3.max(chartData.map(d => d.total));

        const x = d3.scaleLinear()
            .domain([0, maxCount])
            .range([margin.left, width - margin.right]);

        const y = d3.scaleBand()
            .domain(chartData.map(d => d.question))
            .range([margin.top, height - margin.bottom])
            .padding(0.3);

        const colors = d3.scaleOrdinal()
            .domain([1,2,3,4,5,6,7])
            .range([
                "#f7e1b5","#f3c97b","#e9b44c",
                "#c89b3c","#8ab4d0","#5e8bb3","#2f5d8c"
            ]);

        // Draw bars
        chartData.forEach(d => {
            let x0 = margin.left;

            d.counts.forEach((count, idx) => {
                const w = x(count) - x(0);

                if (w > 0) {
                    svg.append("rect")
                        .attr("x", x0)
                        .attr("y", y(d.question))
                        .attr("width", w)
                        .attr("height", y.bandwidth())
                        .attr("fill", colors(idx + 1))
                        .attr("stroke", "#fff")
                        .attr("stroke-width", 1)
                        .style("cursor", "pointer")
                        .on("mousemove", evt => showTooltip(evt, d, idx + 1, count))
                        .on("mouseleave", hideTooltip);

                    x0 += w;
                }
            });

            // Question labels
            svg.append("text")
                .attr("x", margin.left - 15)
                .attr("y", y(d.question) + y.bandwidth() / 2)
                .attr("dy", "0.35em")
                .attr("text-anchor", "end")
                .attr("font-size", 14)
                .attr("fill", "#333")
                .text(d.question);

            // Average scores
            svg.append("text")
                .attr("x", width - margin.right + 20)
                .attr("y", y(d.question) + y.bandwidth() / 2)
                .attr("dy", "0.35em")
                .attr("font-size", 14)
                .attr("font-weight", "600")
                .attr("fill", "#333")
                .text(d.avg.toFixed(2));
        });

        // X-axis
        svg.append("g")
            .attr("transform", `translate(0, ${margin.top - 30})`)
            .call(d3.axisTop(x).ticks(maxCount).tickSize(0))
            .call(g => {
                g.select(".domain").remove();
                g.selectAll("text")
                    .attr("font-size", 12)
                    .attr("fill", "#666");
            });

        // Axis label
        svg.append("text")
            .attr("x", (margin.left + width - margin.right) / 2)
            .attr("y", margin.top - 50)
            .attr("text-anchor", "middle")
            .attr("font-size", 13)
            .attr("fill", "#666")
            .text("Number of Participants");

        // Average label
        svg.append("text")
            .attr("x", width - margin.right + 20)
            .attr("y", margin.top - 50)
            .attr("font-size", 13)
            .attr("font-weight", "600")
            .attr("fill", "#666")
            .text("Avg");

        drawLegend(svg, width, height, margin, colors);
    }

    function drawLegend(svg, width, height, margin, colors) {
        const legendY = height - 55;
        const itemWidth = 80;
        
        // Center based on the chart area (between left and right margins)
        const chartCenterX = (margin.left + (width - margin.right)) / 2;
        const totalWidth = itemWidth * 7;
        const startX = chartCenterX - totalWidth / 2;

        // Left label
        svg.append("text")
            .attr("x", startX - 10)
            .attr("y", legendY + 11)
            .attr("text-anchor", "end")
            .attr("font-weight", "600")
            .attr("font-size", 13)
            .attr("fill", "#333")
            .text("Strongly Disagree");

        // Right label
        svg.append("text")
            .attr("x", startX + totalWidth + 10)
            .attr("y", legendY + 11)
            .attr("text-anchor", "start")
            .attr("font-weight", "600")
            .attr("font-size", 13)
            .attr("fill", "#333")
            .text("Strongly Agree");

        d3.range(1, 8).forEach((v, i) => {
            svg.append("rect")
                .attr("x", startX + i * itemWidth)
                .attr("y", legendY)
                .attr("width", 22)
                .attr("height", 22)
                .attr("fill", colors(v))
                .attr("stroke", "#ccc")
                .attr("stroke-width", 1)
                .attr("rx", 2);

            svg.append("text")
                .attr("x", startX + i * itemWidth + 30)
                .attr("y", legendY + 16)
                .attr("font-size", 13)
                .attr("fill", "#666")
                .text(v);
        });
    }

    function showTooltip(evt, row, rating, count) {
        const percent = ((count / row.total) * 100).toFixed(1);

        tooltip.style.left = evt.pageX + 15 + "px";
        tooltip.style.top = evt.pageY + 15 + "px";
        tooltip.style.opacity = 1;

        tooltip.innerHTML = `
            <div style="font-weight: 600; margin-bottom: 6px;">${row.question}</div>
            <div style="font-size: 12px; color: #666; margin-bottom: 8px;">${row.section}</div>
            <div style="border-top: 1px solid #e5e5e5; padding-top: 8px;">
                <div><strong>Rating:</strong> ${rating} — ${ratingLabels[rating]}</div>
                <div><strong>Count:</strong> ${count} (${percent}%)</div>
            </div>
        `;
    }

    function hideTooltip() {
        tooltip.style.opacity = 0;
    }
</script>

<div class="wrapper">
    <!-- <h3>Subjective Ratings – Likert Scale</h3> -->
    <p class="desc">Distribution of participant responses across 7-point rating scale</p>

    <div bind:this={container}></div>
    <div bind:this={tooltip} class="tooltip"></div>
</div>

<style>
    .wrapper {
        padding: 20px;
        max-width: 1500px;
        margin: 0 auto;
    }

    h3 {
        font-size: 18px;
        font-weight: 600;
        color: #222;
        margin-bottom: 8px;
    }

    .desc {
        color: #666;
        font-size: 14px;
        margin-bottom: 20px;
    }

    .tooltip {
        position: absolute;
        background: white;
        border: 1px solid #ddd;
        padding: 12px 14px;
        border-radius: 6px;
        font-size: 13px;
        box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        pointer-events: none;
        opacity: 0;
        transition: opacity 0.2s ease;
        z-index: 1000;
        max-width: 320px;
        line-height: 1.5;
    }
</style>