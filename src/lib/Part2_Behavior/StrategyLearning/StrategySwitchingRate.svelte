<script lang="ts">
    import { onMount } from "svelte";
    import * as XLSX from "xlsx";
    import * as d3 from "d3";

    function isStrategyEvent(log: string) {
        if (!log) return false;
        log = log.toLowerCase();
        return (
            log.startsWith("strategy_selected_single_agent") ||
            log.startsWith("strategy_selected_voting") ||
            log.startsWith("strategy_selected_sequential")
        );
    }

    let perParticipantStats = {};
    let pairedLevel1: number[] = [];
    let pairedLevel2: number[] = [];
    let significance = null;
    let loading = true;
    let participantList = [];
    let chartContainer: HTMLDivElement;
    
    // Debug info
    let debugInfo = "";

    onMount(async () => {
        try {
            const file = await fetch("/data/LogData.xlsx");
            const buffer = await file.arrayBuffer();
            const workbook = XLSX.read(buffer);

            debugInfo += `Found ${workbook.SheetNames.length} sheets\n`;

            workbook.SheetNames.forEach(sheet => {
                const raw = XLSX.utils.sheet_to_json(workbook.Sheets[sheet], { defval: null });
                
                debugInfo += `Sheet: ${sheet}, rows: ${raw.length}\n`;
                
                const parsed = raw
                    .map(r => ({
                        time: Number(r.time),
                        log: String(r.log),
                        level: String(r.level)
                    }))
                    .filter(r => !isNaN(r.time))
                    .sort((a, b) => a.time - b.time);

                debugInfo += `  Parsed: ${parsed.length} rows\n`;

                const grouped = d3.group(parsed, d => d.level);
                const levelStats = {};

                ["level1", "level2", "level3"].forEach(level => {
                    const rows = grouped.get(level);
                    if (!rows || rows.length === 0) {
                        debugInfo += `  ${level}: NO DATA\n`;
                        return;
                    }

                    debugInfo += `  ${level}: ${rows.length} rows\n`;

                    let lastStrategy: string | null = null;
                    let switches = 0;

                    rows.forEach(rc => {
                        if (isStrategyEvent(rc.log)) {
                            if (lastStrategy !== null && lastStrategy !== rc.log) {
                                switches += 1;
                            }
                            lastStrategy = rc.log;
                        }
                    });

                    const total = rows.length;
                    const rate = total === 0 ? 0 : switches / total;
                    levelStats[level] = { switches, total, rate };
                    
                    debugInfo += `    switches: ${switches}, rate: ${(rate*100).toFixed(2)}%\n`;
                });

                perParticipantStats[sheet] = levelStats;

                if (levelStats["level1"] && levelStats["level2"]) {
                    pairedLevel1.push(levelStats["level1"].rate);
                    pairedLevel2.push(levelStats["level2"].rate);
                    participantList.push({
                        name: sheet,
                        level1: levelStats["level1"].rate,
                        level2: levelStats["level2"].rate,
                        change: levelStats["level2"].rate - levelStats["level1"].rate
                    });
                }
            });

            debugInfo += `\nTotal paired: ${participantList.length}\n`;

            if (participantList.length > 0) {
                significance = computeSignificance(pairedLevel1, pairedLevel2);
                participantList.sort((a, b) => a.change - b.change);
                
                loading = false;
                
                // Wait for DOM to render
                setTimeout(() => {
                    if (chartContainer) {
                        drawChart();
                    }
                }, 100);
            } else {
                loading = false;
                debugInfo += "ERROR: No participants with both level1 and level2\n";
            }
        } catch (error) {
            loading = false;
            debugInfo += `\nERROR: ${error.message}\n`;
            console.error(error);
        }
    });

    function mean(arr: number[]) {
        return arr.reduce((a, b) => a + b, 0) / arr.length;
    }

    function std(arr: number[]) {
        const m = mean(arr);
        return Math.sqrt(arr.map(x => (x - m) ** 2).reduce((a, b) => a + b, 0) / arr.length);
    }

    function pairedT(a: number[], b: number[]) {
        const diff = a.map((v, i) => v - b[i]);
        const m = mean(diff);
        const sd = std(diff);
        return m / (sd / Math.sqrt(diff.length));
    }

    function signTest(a: number[], b: number[]) {
        let improved = 0;
        a.forEach((v, i) => { if (b[i] < v) improved++; });
        return { improved, total: a.length };
    }

    function cohenD(a: number[], b: number[]) {
        const diff = a.map((v, i) => v - b[i]);
        return mean(diff) / std(diff);
    }

    function computeSignificance(a: number[], b: number[]) {
        if (a.length === 0) return null;
        return {
            n: a.length,
            mean_level1: mean(a),
            mean_level2: mean(b),
            paired_t: pairedT(a, b),
            sign: signTest(a, b),
            cohen_d: cohenD(a, b)
        };
    }

    function drawChart() {
        if (!chartContainer) return;
        
        const container = d3.select(chartContainer);
        container.selectAll("*").remove();

        const width = 800;
        const height = Math.max(350, participantList.length * 25);
        const margin = { top: 40, right: 60, bottom: 40, left: 200 };

        const svg = container.append("svg")
            .attr("width", width)
            .attr("height", height);

        const x = d3.scaleLinear()
            .domain([0, Math.max(...participantList.map(d => Math.max(d.level1, d.level2))) * 1.1])
            .range([margin.left, width - margin.right]);

        const y = d3.scaleBand()
            .domain(participantList.map(d => d.name))
            .range([margin.top, height - margin.bottom])
            .padding(0.25);

        // X axis
        svg.append("g")
            .attr("transform", `translate(0,${height - margin.bottom})`)
            .call(d3.axisBottom(x).ticks(5).tickFormat(d => (d * 100).toFixed(0) + "%"));

        // Y axis
        svg.append("g")
            .attr("transform", `translate(${margin.left},0)`)
            .call(d3.axisLeft(y))
            .selectAll("text")
            .style("font-size", "10px");

        // Level 1 bars
        svg.selectAll(".bar1")
            .data(participantList)
            .enter()
            .append("rect")
            .attr("x", margin.left)
            .attr("y", d => y(d.name))
            .attr("width", d => x(d.level1) - margin.left)
            .attr("height", y.bandwidth() / 2 - 1)
            .attr("fill", "#6366f1")
            .attr("opacity", 0.7);

        // Level 2 bars
        svg.selectAll(".bar2")
            .data(participantList)
            .enter()
            .append("rect")
            .attr("x", margin.left)
            .attr("y", d => y(d.name) + y.bandwidth() / 2)
            .attr("width", d => x(d.level2) - margin.left)
            .attr("height", y.bandwidth() / 2 - 1)
            .attr("fill", "#ec4899")
            .attr("opacity", 0.7);

        // Legend
        const legend = svg.append("g")
            .attr("transform", `translate(${width - 150}, 20)`);

        legend.append("rect").attr("width", 15).attr("height", 15).attr("fill", "#6366f1");
        legend.append("text").attr("x", 20).attr("y", 12).text("Level 1").style("font-size", "12px");
        
        legend.append("rect").attr("y", 20).attr("width", 15).attr("height", 15).attr("fill", "#ec4899");
        legend.append("text").attr("x", 20).attr("y", 32).text("Level 2").style("font-size", "12px");
    }
</script>

<style>
    .box {
        background: white;
        padding: 20px;
        border-radius: 8px;
        margin: 20px 0;
        box-shadow: 0 1px 3px rgba(0,0,0,0.1);
    }

    h3 {
        margin: 0 0 15px 0;
        font-size: 18px;
    }

    .stats {
        display: flex;
        gap: 20px;
        margin-bottom: 20px;
    }

    .stat {
        flex: 1;
        padding: 15px;
        background: #f8fafc;
        border-radius: 6px;
    }

    .stat-label {
        font-size: 12px;
        color: #64748b;
        margin-bottom: 5px;
    }

    .stat-value {
        font-size: 24px;
        font-weight: 600;
    }

    .note {
        font-size: 13px;
        color: #64748b;
        margin-top: 15px;
        padding: 10px;
        background: #f1f5f9;
        border-radius: 4px;
    }

    .debug {
        background: #1e293b;
        color: #e2e8f0;
        padding: 15px;
        border-radius: 6px;
        font-family: monospace;
        font-size: 12px;
        white-space: pre-wrap;
        margin-top: 20px;
        max-height: 400px;
        overflow-y: auto;
    }
</style>

{#if loading}
    <div class="box">Loading...</div>
{:else if participantList.length === 0}
    <div class="box">
        <h3>Error: No Data Found</h3>
        <p>Could not find participants with both level1 and level2 data.</p>
        <div class="debug">{debugInfo}</div>
    </div>
{:else}
    <div class="box">
        <h3>Paired Level Comparison (Level1 → Level2)</h3>
        
        <div class="stats">
            <div class="stat">
                <div class="stat-label">Level 1 Avg</div>
                <div class="stat-value">{(significance.mean_level1 * 100).toFixed(2)}%</div>
            </div>
            <div class="stat">
                <div class="stat-label">Level 2 Avg</div>
                <div class="stat-value">{(significance.mean_level2 * 100).toFixed(2)}%</div>
            </div>
            <div class="stat">
                <div class="stat-label">Change</div>
                <div class="stat-value" style="color: {significance.mean_level2 < significance.mean_level1 ? '#22c55e' : '#ef4444'}">
                    {((significance.mean_level2 - significance.mean_level1) * 100).toFixed(2)}%
                </div>
            </div>
        </div>

        <div class="note">
            <strong>Stats:</strong> t = {significance.paired_t.toFixed(3)}, 
            Cohen's d = {significance.cohen_d.toFixed(3)}, 
            Improved: {significance.sign.improved}/{significance.sign.total} ({((significance.sign.improved/significance.sign.total)*100).toFixed(1)}%)
        </div>
    </div>

    <div class="box">
        <h3>Per-Participant Switching Rate</h3>
        <div bind:this={chartContainer}></div>
    </div>

    <!-- Debug info - remove after fixing -->
{/if}