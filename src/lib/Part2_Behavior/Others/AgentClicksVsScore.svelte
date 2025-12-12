<script lang="ts">
    import { onMount } from "svelte";
    import * as XLSX from "xlsx";
    import * as d3 from "d3";

    let loading = true;
    let attempts = [];
    let container1: HTMLDivElement;
    let container2: HTMLDivElement;
    
    let level1Stats = { avgClicks: 0, avgScore: 0, passRate: 0, avgAttempts: 0 };
    let level2Stats = { avgClicks: 0, avgScore: 0, passRate: 0, avgAttempts: 0 };

    onMount(async () => {
        await loadAndAnalyze();
        loading = false;
        
        // Draw charts after a brief delay to ensure DOM is ready
        setTimeout(() => {
            console.log("Attempting to draw charts...");
            console.log("Container1:", container1);
            console.log("Container2:", container2);
            if (container1 && container2) {
                drawCharts();
            } else {
                console.error("Containers not ready!");
            }
        }, 500);
    });

    async function loadAndAnalyze() {
        try {
            const response = await fetch("/data/LogData.xlsx");
            const buffer = await response.arrayBuffer();
            const workbook = XLSX.read(buffer, { type: "array" });

            workbook.SheetNames.forEach(userName => {
                const sheet = workbook.Sheets[userName];
                const logs = XLSX.utils.sheet_to_json(sheet, { defval: "" });
                
                if (logs && logs.length > 0) {
                    parseUserAttempts(userName, logs);
                }
            });

            console.log("Total attempts:", attempts.length);
            console.log("Sample attempts:", attempts.slice(0, 5));
            
            calculateStats();
        } catch (error) {
            console.error("Error loading data:", error);
        }
    }

    function parseUserAttempts(userName, logs) {
        if (!logs || logs.length === 0) return;
        
        let currentLevel = null;
        let currentAttempt = null;

        logs.forEach((log, index) => {
            if (!log) return;
            
            const level = log.level || "";
            const action = log.log || "";

            // Update current level when we see a level
            if (level) {
                currentLevel = level;
            }

            // New attempt starts with simulation_start
            if (action.includes("simulation_start")) {
                // Save previous attempt if it has a score
                if (currentAttempt && currentAttempt.score > 0) {
                    attempts.push({...currentAttempt});
                }
                // Start new attempt
                currentAttempt = {
                    user: userName,
                    level: currentLevel,
                    agentClicks: 0,
                    reportClicks: 0,
                    score: 0
                };
            }

            // If no attempt started yet, create one
            if (!currentAttempt && currentLevel) {
                currentAttempt = {
                    user: userName,
                    level: currentLevel,
                    agentClicks: 0,
                    reportClicks: 0,
                    score: 0
                };
            }

            if (currentAttempt) {
                // Count actions
                if (action.includes("agent_clicked")) {
                    currentAttempt.agentClicks++;
                }
                if (action.includes("report_clicked")) {
                    currentAttempt.reportClicks++;
                }

                // Get score
                if (action.includes("scores:")) {
                    const match = action.match(/scores:([\d.]+)/);
                    if (match) {
                        currentAttempt.score = parseFloat(match[1]);
                    }
                }
            }
        });

        // Push last attempt
        if (currentAttempt && currentAttempt.score > 0) {
            attempts.push({...currentAttempt});
        }
        
        console.log("User:", userName, "Attempts:", attempts.filter(a => a.user === userName).length);
    }

    function calculateStats() {
        const level1Attempts = attempts.filter(a => a.level === "level1");
        const level2Attempts = attempts.filter(a => a.level === "level2");

        if (level1Attempts.length > 0) {
            level1Stats.avgClicks = (level1Attempts.reduce((s, a) => s + a.agentClicks, 0) / level1Attempts.length).toFixed(1);
            level1Stats.avgScore = (level1Attempts.reduce((s, a) => s + a.score, 0) / level1Attempts.length).toFixed(2);
            level1Stats.passRate = ((level1Attempts.filter(a => a.score >= 8).length / level1Attempts.length) * 100).toFixed(0);
            
            const users = [...new Set(level1Attempts.map(a => a.user))];
            level1Stats.avgAttempts = (level1Attempts.length / users.length).toFixed(1);
        }

        if (level2Attempts.length > 0) {
            level2Stats.avgClicks = (level2Attempts.reduce((s, a) => s + a.agentClicks, 0) / level2Attempts.length).toFixed(1);
            level2Stats.avgScore = (level2Attempts.reduce((s, a) => s + a.score, 0) / level2Attempts.length).toFixed(2);
            level2Stats.passRate = ((level2Attempts.filter(a => a.score >= 8).length / level2Attempts.length) * 100).toFixed(0);
            
            const users = [...new Set(level2Attempts.map(a => a.user))];
            level2Stats.avgAttempts = (level2Attempts.length / users.length).toFixed(1);
        }
    }

    function drawCharts() {
        setTimeout(() => {
            if (container1 && container2) {
                drawScatterPlot(container1, "level1", "#f28e2b");
                drawScatterPlot(container2, "level2", "#4e79a7");
            }
        }, 100);
    }

    function drawScatterPlot(container, level, color) {
        if (!container) {
            console.error("Container not found for", level);
            return;
        }
        
        try {
            // Clear container safely
            while (container.firstChild) {
                container.removeChild(container.firstChild);
            }
            
            const data = attempts.filter(a => a.level === level && a.score > 0);
            
            if (data.length === 0) {
                const msg = document.createElement('div');
                msg.style.padding = '40px';
                msg.style.textAlign = 'center';
                msg.style.color = '#999';
                msg.textContent = 'No data available for ' + level;
                container.appendChild(msg);
                return;
            }
            
            console.log(level, "data points:", data.length);
            
            const width = 600;
            const height = 400;
            const margin = { top: 30, right: 30, bottom: 60, left: 60 };

            const svg = d3.select(container)
                .append("svg")
                .attr("width", "100%")
                .attr("height", height)
                .attr("viewBox", "0 0 " + width + " " + height);

            const maxClicks = d3.max(data, d => d.agentClicks) || 10;

            const x = d3.scaleLinear()
                .domain([0, maxClicks + 2])
                .range([margin.left, width - margin.right]);

            const y = d3.scaleLinear()
                .domain([0, 10])
                .range([height - margin.bottom, margin.top]);

            // Pass line at score = 8
            svg.append("line")
                .attr("x1", margin.left)
                .attr("x2", width - margin.right)
                .attr("y1", y(8))
                .attr("y2", y(8))
                .attr("stroke", "#e74c3c")
                .attr("stroke-width", 2)
                .attr("stroke-dasharray", "5,5");

            svg.append("text")
                .attr("x", width - margin.right - 5)
                .attr("y", y(8) - 5)
                .attr("text-anchor", "end")
                .attr("font-size", 12)
                .attr("fill", "#e74c3c")
                .text("Pass threshold (8.0)");

            // Scatter points
            svg.selectAll("circle")
                .data(data)
                .enter()
                .append("circle")
                .attr("cx", d => x(d.agentClicks))
                .attr("cy", d => y(d.score))
                .attr("r", 6)
                .attr("fill", color)
                .attr("opacity", 0.6)
                .attr("stroke", "white")
                .attr("stroke-width", 1);

            // X axis
            svg.append("g")
                .attr("transform", "translate(0," + (height - margin.bottom) + ")")
                .call(d3.axisBottom(x).ticks(10))
                .selectAll("text")
                .attr("font-size", 12);

            svg.append("text")
                .attr("x", (margin.left + width - margin.right) / 2)
                .attr("y", height - 10)
                .attr("text-anchor", "middle")
                .attr("font-size", 14)
                .attr("fill", "#333")
                .text("Number of Agent Clicks");

            // Y axis
            svg.append("g")
                .attr("transform", "translate(" + margin.left + ",0)")
                .call(d3.axisLeft(y).ticks(10))
                .selectAll("text")
                .attr("font-size", 12);

            svg.append("text")
                .attr("transform", "rotate(-90)")
                .attr("x", -(margin.top + height - margin.bottom) / 2)
                .attr("y", 15)
                .attr("text-anchor", "middle")
                .attr("font-size", 14)
                .attr("fill", "#333")
                .text("Score");

            // Title
            svg.append("text")
                .attr("x", width / 2)
                .attr("y", 20)
                .attr("text-anchor", "middle")
                .attr("font-size", 16)
                .attr("font-weight", "600")
                .text(level.toUpperCase() + ": Agent Clicks vs Score");
                
        } catch (error) {
            console.error("Error drawing chart for", level, error);
            const errMsg = document.createElement('div');
            errMsg.style.padding = '40px';
            errMsg.style.textAlign = 'center';
            errMsg.style.color = '#e74c3c';
            errMsg.textContent = 'Error drawing chart';
            container.appendChild(errMsg);
        }
    }
</script>

{#if loading}
    <div class="loading">Loading and analyzing data...</div>
{:else}
    <div class="container">
        <h2>Agent Clicks vs Score Analysis</h2>
        <p class="desc">Each point represents one attempt. More agent clicks = better score?</p>

        <!-- Summary Stats -->
        <div class="stats-grid">
            <div class="stat-card level1">
                <h3>Level 1</h3>
                <div class="stat-row">
                    <span>Avg Agent Clicks:</span>
                    <strong>{level1Stats.avgClicks}</strong>
                </div>
                <div class="stat-row">
                    <span>Avg Score:</span>
                    <strong>{level1Stats.avgScore}</strong>
                </div>
                <div class="stat-row">
                    <span>Pass Rate:</span>
                    <strong>{level1Stats.passRate}%</strong>
                </div>
                <div class="stat-row">
                    <span>Avg Attempts per User:</span>
                    <strong>{level1Stats.avgAttempts}</strong>
                </div>
            </div>

            <div class="stat-card level2">
                <h3>Level 2</h3>
                <div class="stat-row">
                    <span>Avg Agent Clicks:</span>
                    <strong>{level2Stats.avgClicks}</strong>
                </div>
                <div class="stat-row">
                    <span>Avg Score:</span>
                    <strong>{level2Stats.avgScore}</strong>
                </div>
                <div class="stat-row">
                    <span>Pass Rate:</span>
                    <strong>{level2Stats.passRate}%</strong>
                </div>
                <div class="stat-row">
                    <span>Avg Attempts per User:</span>
                    <strong>{level2Stats.avgAttempts}</strong>
                </div>
            </div>
        </div>

        <!-- Charts -->
        <div class="charts-container">
            <div class="chart-wrapper">
                <div bind:this={container1} style="border: 1px solid #eee; min-height: 400px;"></div>
            </div>
            
            <div class="chart-wrapper">
                <div bind:this={container2} style="border: 1px solid #eee; min-height: 400px;"></div>
            </div>
        </div>

        <div class="insights">
            <h3>Key Insights</h3>
            <ul>
                <li>Red dashed line shows the passing threshold (8.0 points)</li>
                <li>Each dot = one attempt by a user</li>
                <li>Level 1 attempts: {attempts.filter(a => a.level === "level1").length} total</li>
                <li>Level 2 attempts: {attempts.filter(a => a.level === "level2").length} total</li>
            </ul>
        </div>
    </div>
{/if}

<style>
    .loading {
        padding: 40px;
        text-align: center;
        color: #666;
    }

    .container {
        padding: 20px;
        max-width: 1300px;
        margin: 0 auto;
    }

    h2 {
        font-size: 20px;
        margin-bottom: 8px;
    }

    .desc {
        color: #666;
        margin-bottom: 30px;
        font-size: 14px;
    }

    .stats-grid {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 20px;
        margin-bottom: 30px;
    }

    .stat-card {
        background: white;
        padding: 20px;
        border-radius: 8px;
        box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        border-left: 4px solid;
    }

    .stat-card.level1 {
        border-left-color: #f28e2b;
    }

    .stat-card.level2 {
        border-left-color: #4e79a7;
    }

    .stat-card h3 {
        font-size: 18px;
        margin-bottom: 12px;
        color: #333;
    }

    .stat-row {
        display: flex;
        justify-content: space-between;
        padding: 8px 0;
        font-size: 14px;
    }

    .stat-row strong {
        color: #333;
        font-size: 16px;
    }

    .charts-container {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 20px;
        margin-bottom: 30px;
    }

    .chart-wrapper {
        background: white;
        padding: 20px;
        border-radius: 8px;
        box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        min-height: 450px;
    }

    .insights {
        background: white;
        padding: 20px;
        border-radius: 8px;
        box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }

    .insights h3 {
        font-size: 16px;
        margin-bottom: 12px;
    }

    .insights ul {
        margin: 0;
        padding-left: 20px;
    }

    .insights li {
        margin: 8px 0;
        color: #666;
        font-size: 14px;
    }
</style>