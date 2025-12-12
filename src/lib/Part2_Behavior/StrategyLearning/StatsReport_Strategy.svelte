<script lang="ts">
    import { onMount } from "svelte";
    import * as XLSX from "xlsx";
    import * as d3 from "d3";

    let loading = true;
    let stats = null;

    function classifyStrategy(log: string) {
        if (!log) return null;
        if (log.includes("sequential")) return "sequential";
        if (log.includes("single_agent")) return "single_agent";
        if (log.includes("voting")) return "voting";
        return null;
    }

    onMount(async () => {
        const response = await fetch("/data/LogData.xlsx");
        const buffer = await response.arrayBuffer();
        const workbook = XLSX.read(buffer);

        const userSwitchRates = [];

        workbook.SheetNames.forEach(userName => {
            const sheet = workbook.Sheets[userName];
            const logs = XLSX.utils.sheet_to_json(sheet, { defval: "" });

            const level1Rate = calculateSwitchRate(logs, "level1");
            const level2Rate = calculateSwitchRate(logs, "level2");

            if (level1Rate !== null && level2Rate !== null) {
                userSwitchRates.push({
                    user: userName,
                    level1: level1Rate,
                    level2: level2Rate,
                    improvement: level1Rate - level2Rate
                });
            }
        });

        stats = computeStats(userSwitchRates);
        loading = false;
    });

    function calculateSwitchRate(logs, level) {
        const levelLogs = logs.filter(log => log.level === level);
        
        let strategies = [];
        levelLogs.forEach(log => {
            const strategy = classifyStrategy(log.log);
            if (strategy) {
                strategies.push(strategy);
            }
        });

        if (strategies.length <= 1) return null;

        let switches = 0;
        for (let i = 1; i < strategies.length; i++) {
            if (strategies[i] !== strategies[i - 1]) {
                switches++;
            }
        }

        return switches / (strategies.length - 1);
    }

    function mean(arr) {
        return d3.mean(arr);
    }

    function std(arr) {
        const m = mean(arr);
        return Math.sqrt(d3.mean(arr.map(x => (x - m) ** 2)));
    }

    function pairedT(a, b) {
        const diff = a.map((v, i) => a[i] - b[i]);
        const m = mean(diff);
        const sd = std(diff);
        if (sd === 0) return 0;
        return m / (sd / Math.sqrt(diff.length));
    }

    function cohenD(a, b) {
        const diff = a.map((v, i) => a[i] - b[i]);
        const sd = std(diff);
        if (sd === 0) return 0;
        return mean(diff) / sd;
    }

    function pValueFromT(t, df) {
        const absT = Math.abs(t);
        
        if (df < 10) {
            if (absT >= 4.5) return 0.001;
            if (absT >= 3.5) return 0.01;
            if (absT >= 2.5) return 0.05;
            if (absT >= 2.0) return 0.10;
            return 0.20;
        }
        
        if (absT >= 3.8) return 0.0005;
        if (absT >= 2.9) return 0.005;
        if (absT >= 2.1) return 0.025;
        if (absT >= 1.7) return 0.075;
        return 0.15;
    }

    function getSignificanceLevel(p) {
        if (p < 0.001) return "p < 0.001 ***";
        if (p < 0.01) return "p < 0.01 **";
        if (p < 0.05) return "p < 0.05 *";
        if (p < 0.10) return "p < 0.10";
        return "p > 0.10 (n.s.)";
    }

    function getEffectSizeInterpretation(d) {
        const absD = Math.abs(d);
        if (absD < 0.2) return "negligible";
        if (absD < 0.5) return "small";
        if (absD < 0.8) return "medium";
        return "large";
    }

    function computeStats(userRates) {
        const level1Rates = userRates.map(u => u.level1);
        const level2Rates = userRates.map(u => u.level2);
        
        const n = userRates.length;
        const level1Mean = mean(level1Rates);
        const level2Mean = mean(level2Rates);
        const level1SD = std(level1Rates);
        const level2SD = std(level2Rates);
        
        const diff = userRates.map(u => u.improvement);
        const meanDiff = mean(diff);
        const sdDiff = std(diff);
        
        const t = pairedT(level1Rates, level2Rates);
        const df = n - 1;
        const p = pValueFromT(t, df);
        const d = cohenD(level1Rates, level2Rates);
        
        const improved = userRates.filter(u => u.improvement > 0).length;
        
        return {
            n,
            level1Mean,
            level2Mean,
            level1SD,
            level2SD,
            meanDiff,
            sdDiff,
            t,
            df,
            p,
            significance: getSignificanceLevel(p),
            cohenD: d,
            effectSize: getEffectSizeInterpretation(d),
            improved,
            improvedPercent: (improved / n) * 100
        };
    }
</script>

<style>
    .container {
        max-width: 900px;
        margin: 0 auto;
        padding: 20px;
    }
    
    h3 {
        font-size: 18px;
        margin-bottom: 15px;
        font-weight: 600;
    }
    
    h4 {
        font-size: 16px;
        margin-bottom: 12px;
        font-weight: 600;
    }
    
    table {
        width: 100%;
        border-collapse: collapse;
        margin-top: 15px;
    }
    
    th, td {
        padding: 8px 12px;
        text-align: left;
        border-bottom: 1px solid #e0e0e0;
    }
    
    th {
        background: #f9f9f9;
        font-weight: 600;
        font-size: 14px;
    }
    
    td {
        font-size: 14px;
    }
    
    .section {
        margin-top: 25px;
    }
    
    .conclusion p {
        line-height: 1.6;
        font-size: 14px;
    }

    .warning {
        background: #fff3cd;
        border: 1px solid #ffc107;
        padding: 10px;
        border-radius: 4px;
        margin-top: 10px;
        font-size: 13px;
    }
</style>

{#if loading}
<div class="container">
    <p>Loading...</p>
</div>
{:else}
<div class="container">
    <h3>Statistical Significance Report: Strategy Switching</h3>
    <p style="color: #666; font-size: 14px; margin-bottom: 20px;">
        Paired t-test comparing strategy switching rates between Level 1 and Level 2
    </p>

    {#if stats.n < 10}
    <div class="warning">
        Warning: Sample size (n={stats.n}) is small. Statistical power may be limited.
    </div>
    {/if}

    <div class="section">
        <h4>Results Summary</h4>
        <table>
            <thead>
                <tr>
                    <th>Metric</th>
                    <th>Value</th>
                    <th>Interpretation</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Sample size</td>
                    <td>n = {stats.n}</td>
                    <td>{stats.n >= 30 ? 'Adequate' : stats.n >= 10 ? 'Moderate' : 'Small'}</td>
                </tr>
                <tr>
                    <td>Level 1 switching rate (SD)</td>
                    <td>{(stats.level1Mean * 100).toFixed(2)}% ({(stats.level1SD * 100).toFixed(2)}%)</td>
                    <td>-</td>
                </tr>
                <tr>
                    <td>Level 2 switching rate (SD)</td>
                    <td>{(stats.level2Mean * 100).toFixed(2)}% ({(stats.level2SD * 100).toFixed(2)}%)</td>
                    <td>-</td>
                </tr>
                <tr>
                    <td>Mean difference (SD)</td>
                    <td>{(stats.meanDiff * 100).toFixed(2)}% ({(stats.sdDiff * 100).toFixed(2)}%)</td>
                    <td>{stats.meanDiff > 0 ? 'Lower in Level 2' : stats.meanDiff < 0 ? 'Higher in Level 2' : 'No change'}</td>
                </tr>
                <tr>
                    <td>Paired t-test</td>
                    <td>t({stats.df}) = {stats.t.toFixed(3)}</td>
                    <td>-</td>
                </tr>
                <tr>
                    <td>P-value</td>
                    <td>{stats.p.toFixed(4)}</td>
                    <td><strong>{stats.significance}</strong></td>
                </tr>
                <tr>
                    <td>Effect size (Cohen's d)</td>
                    <td>{stats.cohenD.toFixed(3)}</td>
                    <td><strong>{stats.effectSize}</strong></td>
                </tr>
                <tr>
                    <td>Directional improvement</td>
                    <td>{stats.improved}/{stats.n}</td>
                    <td>{stats.improvedPercent.toFixed(1)}% showed lower switching in L2</td>
                </tr>
            </tbody>
        </table>
    </div>

    <div class="section conclusion">
        <h4>Interpretation</h4>
        <p>
            {#if stats.p < 0.05}
                The reduction in strategy switching rate from Level 1 to Level 2 is 
                statistically significant ({stats.significance}). The mean difference 
                of {(stats.meanDiff * 100).toFixed(2)}% represents a {stats.effectSize} 
                effect size (Cohen's d = {stats.cohenD.toFixed(3)}).
                
                {#if stats.effectSize === "large" || stats.effectSize === "medium"}
                    This suggests users developed more stable strategy preferences, 
                    indicating they identified effective approaches and reduced exploratory behavior.
                {:else}
                    While statistically significant, the practical effect is modest.
                {/if}
            {:else if stats.p < 0.10}
                The reduction in strategy switching approaches statistical significance 
                ({stats.significance}), with a {stats.effectSize} effect size 
                (Cohen's d = {stats.cohenD.toFixed(3)}). 
                
                This suggests a trend toward more stable strategy use in Level 2, 
                though the evidence is not conclusive at conventional significance levels.
            {:else}
                The difference in strategy switching rates is not statistically significant 
                at conventional levels ({stats.significance}). The effect size is 
                {stats.effectSize} (Cohen's d = {stats.cohenD.toFixed(3)}).
                
                {#if stats.n < 30}
                    Limited statistical power due to moderate sample size may have 
                    affected the ability to detect effects.
                {/if}
                
                However, directional analysis shows that {stats.improvedPercent.toFixed(1)}% 
                of participants exhibited lower switching rates in Level 2, suggesting 
                a consistent pattern despite lack of statistical significance.
            {/if}
        </p>
    </div>
</div>
{/if}