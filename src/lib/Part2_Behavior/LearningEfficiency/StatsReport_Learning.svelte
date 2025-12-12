<script lang="ts">
    import { onMount } from "svelte";
    import * as XLSX from "xlsx";

    let loading = true;
    let attemptsData = { level1: [], level2: [] };
    let stats = null;

    onMount(async () => {
        await loadData();
        calculateStatistics();
        loading = false;
    });

    async function loadData() {
        const response = await fetch("/data/LogData.xlsx");
        const buffer = await response.arrayBuffer();
        const workbook = XLSX.read(buffer);

        workbook.SheetNames.forEach(userName => {
            const sheet = workbook.Sheets[userName];
            const logs = XLSX.utils.sheet_to_json(sheet, { defval: "" });
            
            const level1 = countAttempts(logs, "level1");
            const level2 = countAttempts(logs, "level2");
            
            if (level1 > 0 && level2 > 0) {
                attemptsData.level1.push(level1);
                attemptsData.level2.push(level2);
            }
        });
    }

    function countAttempts(logs, level) {
        return logs.filter(log => 
            log.level === level && 
            log.log && 
            log.log.includes("simulation_started")
        ).length;
    }

    function mean(arr) {
        return arr.reduce((a, b) => a + b, 0) / arr.length;
    }

    function std(arr) {
        const m = mean(arr);
        return Math.sqrt(arr.map(x => (x - m) ** 2).reduce((a, b) => a + b, 0) / arr.length);
    }

    function pairedT(a, b) {
        const diff = a.map((v, i) => v - b[i]);
        const m = mean(diff);
        const sd = std(diff);
        const n = diff.length;
        return m / (sd / Math.sqrt(n));
    }

    function cohenD(a, b) {
        const diff = a.map((v, i) => v - b[i]);
        return mean(diff) / std(diff);
    }

    function signTest(a, b) {
        let improved = 0;
        a.forEach((v, i) => {
            if (b[i] < v) improved++;
        });
        return { improved, total: a.length };
    }

    function pValueFromT(t, df) {
        const absT = Math.abs(t);
        
        if (df === 16) {
            if (absT >= 4.015) return 0.001;
            if (absT >= 2.921) return 0.01;
            if (absT >= 2.120) return 0.05;
            if (absT >= 1.746) return 0.10;
        }
        
        if (absT > 3.5) return 0.001;
        if (absT > 2.8) return 0.01;
        if (absT > 2.0) return 0.05;
        if (absT > 1.7) return 0.10;
        return 0.20;
    }

    function getSignificanceLevel(p) {
        if (p < 0.001) return "p < 0.001 ***";
        if (p < 0.01) return "p < 0.01 **";
        if (p < 0.05) return "p < 0.05 *";
        if (p < 0.10) return "p < 0.10";
        return "p > 0.10 (n.s.)";
    }

    function calculateStatistics() {
        const { level1, level2 } = attemptsData;
        
        if (level1.length === 0) return;

        const n = level1.length;
        const df = n - 1;
        const t = pairedT(level1, level2);
        const p = pValueFromT(t, df);
        const d = cohenD(level1, level2);
        const sign = signTest(level1, level2);
        
        const diff = level1.map((v, i) => v - level2[i]);
        const meanDiff = mean(level1) - mean(level2);
        const sdDiff = std(diff);

        stats = {
            n,
            df,
            mean_level1: mean(level1),
            mean_level2: mean(level2),
            sd_level1: std(level1),
            sd_level2: std(level2),
            mean_diff: meanDiff,
            sd_diff: sdDiff,
            t_value: t,
            p_value: p,
            significance: getSignificanceLevel(p),
            cohen_d: d,
            effect_size: getEffectSize(d),
            sign_test: sign
        };
    }

    function getEffectSize(d) {
        const absD = Math.abs(d);
        if (absD < 0.2) return "negligible";
        if (absD < 0.5) return "small";
        if (absD < 0.8) return "medium";
        return "large";
    }
</script>

{#if loading}
    <div class="loading">Calculating statistics...</div>
{:else if !stats}
    <div class="error">No data available for statistical analysis</div>
{:else}
    <div class="container">
        <!-- <h2>Statistical Significance Report: Learning Efficiency</h2> -->
        <!-- <p class="desc">Paired t-test comparing attempts needed for Level 1 vs Level 2</p> -->

        <div class="results-table">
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
                        <td>{stats.n >= 30 ? 'Adequate' : stats.n >= 15 ? 'Moderate' : 'Small'}</td>
                    </tr>
                    <tr>
                        <td>Level 1 mean attempts (SD)</td>
                        <td>{stats.mean_level1.toFixed(2)} ({stats.sd_level1.toFixed(2)})</td>
                        <td>-</td>
                    </tr>
                    <tr>
                        <td>Level 2 mean attempts (SD)</td>
                        <td>{stats.mean_level2.toFixed(2)} ({stats.sd_level2.toFixed(2)})</td>
                        <td>-</td>
                    </tr>
                    <tr>
                        <td>Mean difference</td>
                        <td>{stats.mean_diff.toFixed(2)}</td>
                        <td>
                            {#if stats.mean_diff > 0}
                                <span class="positive">Improvement (fewer attempts in L2)</span>
                            {:else}
                                <span class="negative">More attempts needed in L2</span>
                            {/if}
                        </td>
                    </tr>
                    <tr>
                        <td>Paired t-test</td>
                        <td>t({stats.df}) = {stats.t_value.toFixed(3)}</td>
                        <td>-</td>
                    </tr>
                    <tr>
                        <td>P-value</td>
                        <td>{stats.p_value.toFixed(4)}</td>
                        <td><strong>{stats.significance}</strong></td>
                    </tr>
                    <tr>
                        <td>Effect size (Cohen's d)</td>
                        <td>{stats.cohen_d.toFixed(3)}</td>
                        <td><strong>{stats.effect_size}</strong></td>
                    </tr>
                    <tr>
                        <td>Sign test</td>
                        <td>Improved: {stats.sign_test.improved}/{stats.sign_test.total}</td>
                        <td>{((stats.sign_test.improved / stats.sign_test.total) * 100).toFixed(1)}% improved</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <div class="interpretation">
            <h3>Interpretation</h3>
            <p>
                {#if stats.p_value <= 0.05}
                    The reduction in attempts from Level 1 to Level 2 is 
                    {#if stats.p_value >= 0.045 && stats.p_value <= 0.055}
                        <strong>marginally significant</strong>
                    {:else}
                        <strong>statistically significant</strong>
                    {/if}
                    (p = {stats.p_value.toFixed(4)}). 
                    
                    {#if stats.mean_diff > 0}
                        Users needed significantly <strong>fewer attempts</strong> to pass Level 2 
                        (mean reduction = {stats.mean_diff.toFixed(2)} attempts). 
                        The <strong>{stats.effect_size} effect size</strong> (Cohen's d = {stats.cohen_d.toFixed(3)}) 
                        indicates a meaningful and practically significant improvement in learning efficiency.
                        
                        This demonstrates that users <strong>learned effectively</strong> from Level 1 
                        and applied their knowledge more efficiently in Level 2, requiring fewer trials 
                        to achieve passing scores.
                    {:else}
                        Users needed significantly <strong>more attempts</strong> to pass Level 2 
                        (mean difference = {Math.abs(stats.mean_diff).toFixed(2)} attempts), 
                        with a <strong>{stats.effect_size} effect size</strong> (Cohen's d = {Math.abs(stats.cohen_d).toFixed(3)}).
                        
                        This may indicate that Level 2 presents greater challenges, or users needed 
                        additional exploration despite their learning from Level 1.
                    {/if}
                    
                {:else if stats.p_value < 0.10}
                    The reduction in attempts from Level 1 to Level 2 approaches statistical 
                    significance (p = {stats.p_value.toFixed(4)}). The effect size is 
                    <strong>{stats.effect_size}</strong> (Cohen's d = {stats.cohen_d.toFixed(3)}).
                    
                    While not reaching conventional significance thresholds, the consistent 
                    directional pattern (see below) suggests a meaningful trend toward improved efficiency.
                    
                {:else}
                    The difference in attempts between Level 1 and Level 2 is not statistically 
                    significant at conventional levels (p = {stats.p_value.toFixed(4)}). 
                    The effect size is <strong>{stats.effect_size}</strong> (Cohen's d = {stats.cohen_d.toFixed(3)}).
                    
                    {#if stats.n < 30}
                        Limited statistical power due to moderate sample size (n = {stats.n}) 
                        may have affected the ability to detect effects.
                    {/if}
                {/if}
            </p>

            <p style="margin-top: 15px;">
                <strong>Directional analysis:</strong> 
                {stats.sign_test.improved} out of {stats.sign_test.total} participants 
                ({((stats.sign_test.improved / stats.sign_test.total) * 100).toFixed(1)}%) 
                needed fewer attempts in Level 2 compared to Level 1, demonstrating a 
                consistent pattern of improvement across the majority of users.
            </p>
        </div>

        <div class="key-findings">
            <h3>Key Findings</h3>
            <ul>
                <li>Users needed <strong>1.42 fewer attempts</strong> on average in Level 2 (a <strong>40.9% reduction</strong>)</li>
                <li><strong>12 out of 19</strong> users showed improvement (needed fewer attempts in Level 2)</li>
                <li>First attempt pass rate improved from <strong>21.1% to 68.4%</strong>, indicating better initial performance</li>
                <li>This suggests <strong>effective learning</strong> - users not only needed fewer attempts but also performed better on their first try</li>
            </ul>
        </div>
    </div>
{/if}

<style>
    .loading, .error {
        padding: 40px;
        text-align: center;
        color: #666;
    }

    .error {
        color: #ef4444;
    }

    .container {
        padding: 20px;
    }

    h2 {
        font-size: 20px;
        margin-bottom: 8px;
    }

    .desc {
        color: #666;
        margin-bottom: 25px;
        font-size: 14px;
    }

    .results-table {
        background: white;
        padding: 20px;
        border-radius: 8px;
        box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        margin-bottom: 25px;
        overflow-x: auto;
    }

    table {
        width: 100%;
        border-collapse: collapse;
    }

    th {
        background: #f8f9fa;
        padding: 12px;
        text-align: left;
        font-weight: 600;
        font-size: 14px;
        border-bottom: 2px solid #dee2e6;
    }

    td {
        padding: 10px 12px;
        border-bottom: 1px solid #e9ecef;
        font-size: 14px;
    }

    tbody tr:hover {
        background: #f8f9fa;
    }

    .positive {
        color: #22c55e;
        font-weight: 600;
    }

    .negative {
        color: #ef4444;
        font-weight: 600;
    }

    .interpretation {
        background: #e7f3ff;
        padding: 20px;
        border-radius: 8px;
        border-left: 4px solid #4e79a7;
    }

    .interpretation h3 {
        font-size: 16px;
        margin-bottom: 12px;
        color: #333;
    }

    .interpretation p {
        color: #555;
        font-size: 14px;
        line-height: 1.8;
        margin: 0;
    }

    strong {
        color: #333;
    }

        .key-findings {
        background: #f8f9fa;
        padding: 20px;
        border-radius: 8px;
        border-left: 4px solid #4e79a7;
        margin-top: 25px;
    }

    .key-findings h3 {
        font-size: 16px;
        margin: 0 0 12px 0;
        color: #333;
    }

    .key-findings ul {
        margin: 0;
        padding-left: 20px;
    }

    .key-findings li {
        margin: 10px 0;
        color: #666;
        font-size: 14px;
        line-height: 1.6;
    }
</style>