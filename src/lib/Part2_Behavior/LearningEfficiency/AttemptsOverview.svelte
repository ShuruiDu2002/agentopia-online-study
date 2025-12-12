<script lang="ts">
    import { onMount } from "svelte";
    import * as XLSX from "xlsx";
    import * as d3 from "d3";

    let loading = true;
    let userAttempts = [];
    let chartContainer: HTMLDivElement;
    
    // Summary stats
    let level1Avg = 0;
    let level2Avg = 0;
    let improvement = 0;
    let improvedUsers = 0;
    let totalUsers = 0;
    let level1FirstPassRate = 0;
    let level2FirstPassRate = 0;

    onMount(async () => {
        await loadData();
        calculateStats();
        loading = false;
        
        setTimeout(() => {
            if (chartContainer) {
                drawChart();
            }
        }, 100);
    });

    async function loadData() {
        const response = await fetch("/data/LogData.xlsx");
        const buffer = await response.arrayBuffer();
        const workbook = XLSX.read(buffer);

        workbook.SheetNames.forEach(userName => {
            const sheet = workbook.Sheets[userName];
            const logs = XLSX.utils.sheet_to_json(sheet, { defval: "" });
            
            const level1Attempts = countAttempts(logs, "level1");
            const level2Attempts = countAttempts(logs, "level2");
            
            const level1FirstPass = checkFirstPass(logs, "level1");
            const level2FirstPass = checkFirstPass(logs, "level2");
            
            if (level1Attempts > 0 && level2Attempts > 0) {
                userAttempts.push({
                    user: userName,
                    level1: level1Attempts,
                    level2: level2Attempts,
                    improvement: level1Attempts - level2Attempts,
                    level1FirstPass,
                    level2FirstPass
                });
            }
        });

        userAttempts.sort((a, b) => b.improvement - a.improvement);
    }

    function countAttempts(logs, level) {
        return logs.filter(log => 
            log.level === level && 
            log.log && 
            log.log.includes("simulation_started")
        ).length;
    }

    function checkFirstPass(logs, level) {
        const levelLogs = logs.filter(log => log.level === level);
        
        let foundFirstSim = false;
        for (let log of levelLogs) {
            if (log.log && log.log.includes("simulation_started")) {
                foundFirstSim = true;
            }
            if (foundFirstSim && log.log && log.log.startsWith("scores:")) {
                const score = parseFloat(log.log.split(":")[1]);
                return score >= 8;
            }
        }
        return false;
    }

    function calculateStats() {
        if (userAttempts.length === 0) return;
        
        totalUsers = userAttempts.length;
        level1Avg = userAttempts.reduce((sum, u) => sum + u.level1, 0) / totalUsers;
        level2Avg = userAttempts.reduce((sum, u) => sum + u.level2, 0) / totalUsers;
        improvement = level1Avg - level2Avg;
        improvedUsers = userAttempts.filter(u => u.improvement > 0).length;
        
        const level1Passed = userAttempts.filter(u => u.level1FirstPass).length;
        const level2Passed = userAttempts.filter(u => u.level2FirstPass).length;
        
        level1FirstPassRate = (level1Passed / totalUsers) * 100;
        level2FirstPassRate = (level2Passed / totalUsers) * 100;
    }

    function drawChart() {
        if (!chartContainer) return;
        
        const container = d3.select(chartContainer);
        container.selectAll("*").remove();

        const width = 900;
        const height = Math.max(400, userAttempts.length * 30);
        const margin = { top: 40, right: 80, bottom: 60, left: 150 };

        const svg = container.append("svg")
            .attr("width", width)
            .attr("height", height);

        const maxAttempts = Math.max(
            ...userAttempts.map(d => Math.max(d.level1, d.level2))
        );

        const x = d3.scaleLinear()
            .domain([0, maxAttempts + 1.5])
            .range([margin.left, width - margin.right]);

        const y = d3.scaleBand()
            .domain(userAttempts.map(d => d.user))
            .range([margin.top, height - margin.bottom])
            .padding(0.3);

        // X axis
        svg.append("g")
            .attr("transform", `translate(0,${height - margin.bottom})`)
            .call(d3.axisBottom(x).ticks(maxAttempts + 1))
            .selectAll("text")
            .attr("font-size", 12);

        svg.append("text")
            .attr("x", (margin.left + width - margin.right) / 2)
            .attr("y", height - 10)
            .attr("text-anchor", "middle")
            .attr("font-size", 14)
            .text("Number of Attempts");

        // Y axis
        svg.append("g")
            .attr("transform", `translate(${margin.left},0)`)
            .call(d3.axisLeft(y))
            .selectAll("text")
            .attr("font-size", 11);

        // Title
        svg.append("text")
            .attr("x", width / 2)
            .attr("y", 20)
            .attr("text-anchor", "middle")
            .attr("font-size", 16)
            .attr("font-weight", "600")
            .text("Attempts to Pass: Level 1 vs Level 2");

        // Level 1 bars
        svg.selectAll(".bar-level1")
            .data(userAttempts)
            .enter()
            .append("rect")
            .attr("x", margin.left)
            .attr("y", d => y(d.user))
            .attr("width", d => x(d.level1) - margin.left)
            .attr("height", y.bandwidth() / 2 - 2)
            .attr("fill", "#f28e2b")
            .attr("opacity", 0.8);

        // Level 2 bars
        svg.selectAll(".bar-level2")
            .data(userAttempts)
            .enter()
            .append("rect")
            .attr("x", margin.left)
            .attr("y", d => y(d.user) + y.bandwidth() / 2)
            .attr("width", d => x(d.level2) - margin.left)
            .attr("height", y.bandwidth() / 2 - 2)
            .attr("fill", "#4e79a7")
            .attr("opacity", 0.8);

        // Value labels - positioned at the end of bars
        svg.selectAll(".label-level1")
            .data(userAttempts)
            .enter()
            .append("text")
            .attr("x", d => Math.max(x(d.level1) + 5, margin.left + 15))
            .attr("y", d => y(d.user) + y.bandwidth() / 4)
            .attr("dy", "0.35em")
            .attr("font-size", 10)
            .attr("font-weight", "600")
            .attr("fill", "#333")
            .text(d => d.level1);

        svg.selectAll(".label-level2")
            .data(userAttempts)
            .enter()
            .append("text")
            .attr("x", d => Math.max(x(d.level2) + 5, margin.left + 15))
            .attr("y", d => y(d.user) + (y.bandwidth() * 3) / 4)
            .attr("dy", "0.35em")
            .attr("font-size", 10)
            .attr("font-weight", "600")
            .attr("fill", "#333")
            .text(d => d.level2);

        // Legend
        const legend = svg.append("g")
            .attr("transform", `translate(${width - 140}, 30)`);

        legend.append("rect")
            .attr("width", 15)
            .attr("height", 15)
            .attr("fill", "#f28e2b");

        legend.append("text")
            .attr("x", 20)
            .attr("y", 12)
            .attr("font-size", 12)
            .text("Level 1");

        legend.append("rect")
            .attr("y", 20)
            .attr("width", 15)
            .attr("height", 15)
            .attr("fill", "#4e79a7");

        legend.append("text")
            .attr("x", 20)
            .attr("y", 32)
            .attr("font-size", 12)
            .text("Level 2");
    }
</script>

{#if loading}
    <div class="loading">Loading data...</div>
{:else}
    <div class="container">
        <!-- <h2>Attempts Required to Pass Each Level</h2>
        <p class="desc">Lower attempts in Level 2 suggests learning efficiency improvement</p> -->

        <div class="stats-grid">
            <div class="stat-card">
                <div class="stat-label">Level 1 Avg Attempts</div>
                <div class="stat-value orange">{level1Avg.toFixed(2)}</div>
            </div>

            <div class="stat-card">
                <div class="stat-label">Level 2 Avg Attempts</div>
                <div class="stat-value blue">{level2Avg.toFixed(2)}</div>
            </div>

            <div class="stat-card">
                <div class="stat-label">Improvement</div>
                <div class="stat-value" class:positive={improvement > 0} class:negative={improvement < 0}>
                    {improvement > 0 ? '-' : '+'}{Math.abs(improvement).toFixed(2)}
                </div>
                <div class="stat-sublabel">
                    {improvement > 0 ? 'Fewer attempts needed' : 'More attempts needed'}
                </div>
            </div>

            <div class="stat-card">
                <div class="stat-label">Users Improved</div>
                <div class="stat-value">{improvedUsers}/{totalUsers}</div>
                <div class="stat-sublabel">
                    ({((improvedUsers / totalUsers) * 100).toFixed(1)}%)
                </div>
            </div>
        </div>

        <div class="pass-rate-section">
            <h3>First Attempt Pass Rate</h3>
            <div class="pass-rate-grid">
                <div class="pass-rate-card">
                    <div class="pass-rate-label">Level 1</div>
                    <div class="pass-rate-value orange-text">{level1FirstPassRate.toFixed(1)}%</div>
                    <div class="pass-rate-count">
                        {userAttempts.filter(u => u.level1FirstPass).length}/{totalUsers} users
                    </div>
                </div>

                <div class="pass-rate-arrow">→</div>

                <div class="pass-rate-card">
                    <div class="pass-rate-label">Level 2</div>
                    <div class="pass-rate-value blue-text">{level2FirstPassRate.toFixed(1)}%</div>
                    <div class="pass-rate-count">
                        {userAttempts.filter(u => u.level2FirstPass).length}/{totalUsers} users
                    </div>
                </div>

                <div class="pass-rate-card improvement-card">
                    <div class="pass-rate-label">Improvement</div>
                    <div class="pass-rate-value" class:positive={level2FirstPassRate > level1FirstPassRate}>
                        {level2FirstPassRate > level1FirstPassRate ? '+' : ''}{(level2FirstPassRate - level1FirstPassRate).toFixed(1)}%
                    </div>
                    <div class="pass-rate-count">
                        {level2FirstPassRate > level1FirstPassRate ? 'Higher success rate' : 'Lower success rate'}
                    </div>
                </div>
            </div>
        </div>

        <div class="chart-wrapper">
            <div bind:this={chartContainer}></div>
        </div>

        <div class="insights">
            <h3>Key Findings</h3>
            <ul>
                <li>
                    {#if improvement > 0}
                        Users needed <strong>{improvement.toFixed(2)} fewer attempts</strong> on average in Level 2 
                        (a <strong>{((improvement / level1Avg) * 100).toFixed(1)}%</strong> reduction)
                    {:else}
                        Users needed <strong>{Math.abs(improvement).toFixed(2)} more attempts</strong> on average in Level 2
                    {/if}
                </li>
                <li>
                    <strong>{improvedUsers}</strong> out of <strong>{totalUsers}</strong> users 
                    showed improvement (needed fewer attempts in Level 2)
                </li>
                <li>
                    First attempt pass rate improved from <strong>{level1FirstPassRate.toFixed(1)}%</strong> to 
                    <strong>{level2FirstPassRate.toFixed(1)}%</strong>, indicating better initial performance
                </li>
                <li>
                    {#if improvement > 0 && level2FirstPassRate > level1FirstPassRate}
                        This suggests <strong>effective learning</strong> - users not only needed fewer attempts 
                        but also performed better on their first try
                    {:else if improvement > 0}
                        Users became more efficient through multiple attempts
                    {:else}
                        Level 2 may be more challenging or require different strategies
                    {/if}
                </li>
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
    }

    h2 {
        font-size: 20px;
        margin-bottom: 8px;
    }

    h3 {
        font-size: 16px;
        margin-bottom: 15px;
        color: #333;
    }

    .desc {
        color: #666;
        margin-bottom: 25px;
        font-size: 14px;
    }

    .stats-grid {
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 15px;
        margin-bottom: 30px;
    }

    .stat-card {
        background: white;
        padding: 18px;
        border-radius: 8px;
        box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        text-align: center;
    }

    .stat-label {
        font-size: 12px;
        color: #666;
        margin-bottom: 8px;
        font-weight: 500;
    }

    .stat-value {
        font-size: 28px;
        font-weight: 700;
        color: #333;
    }

    .stat-value.orange {
        color: #f28e2b;
    }

    .stat-value.blue {
        color: #4e79a7;
    }

    .stat-value.positive {
        color: #22c55e;
    }

    .stat-value.negative {
        color: #ef4444;
    }

    .stat-sublabel {
        font-size: 11px;
        color: #999;
        margin-top: 4px;
    }

    .pass-rate-section {
        background: white;
        padding: 25px;
        border-radius: 8px;
        box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        margin-bottom: 30px;
    }

    .pass-rate-grid {
        display: grid;
        grid-template-columns: 1fr auto 1fr auto 1fr;
        gap: 20px;
        align-items: center;
    }

    .pass-rate-card {
        text-align: center;
        padding: 15px;
        background: #f8f9fa;
        border-radius: 6px;
    }

    .improvement-card {
        background: #e7f3ff;
    }

    .pass-rate-label {
        font-size: 13px;
        color: #666;
        margin-bottom: 8px;
        font-weight: 500;
    }

    .pass-rate-value {
        font-size: 32px;
        font-weight: 700;
        color: #333;
    }

    .pass-rate-value.orange-text {
        color: #f28e2b;
    }

    .pass-rate-value.blue-text {
        color: #4e79a7;
    }

    .pass-rate-value.positive {
        color: #22c55e;
    }

    .pass-rate-count {
        font-size: 12px;
        color: #999;
        margin-top: 5px;
    }

    .pass-rate-arrow {
        font-size: 32px;
        color: #999;
        font-weight: 300;
    }

    .chart-wrapper {
        background: white;
        padding: 20px;
        border-radius: 8px;
        box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        margin-bottom: 25px;
    }

    .insights {
        background: #f8f9fa;
        padding: 20px;
        border-radius: 8px;
        border-left: 4px solid #4e79a7;
    }

    .insights h3 {
        font-size: 16px;
        margin-bottom: 12px;
        color: #333;
    }

    .insights ul {
        margin: 0;
        padding-left: 20px;
    }

    .insights li {
        margin: 10px 0;
        color: #666;
        font-size: 14px;
        line-height: 1.6;
    }
</style>