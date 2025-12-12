<script lang="ts">
    import { onMount } from "svelte";
    import * as d3 from "d3";

    const preCols = ["Q26", "Q56", "Q57", "Q58", "Q59"];
    const postCols = ["Q68", "Q69", "Q70", "Q71", "Q72"];
    
    const questionOptions = [
        { value: "all", label: "All Questions (Total Score)" },
        { value: "0", label: "Question 1" },
        { value: "1", label: "Question 2" },
        { value: "2", label: "Question 3" },
        { value: "3", label: "Question 4" },
        { value: "4", label: "Question 5" }
    ];

    let stats = null;
    let loading = true;
    let selectedQuestion = "all";
    let rawData = null;

    onMount(async () => {
        const raw = await d3.csv("/data/Survey.csv");
        const rows = raw.slice(2);
        rawData = rows;
        
        calculateStats();
        loading = false;
    });

    function calculateStats() {
        if (!rawData) return;
        
        let preScores, postScores;
        
        if (selectedQuestion === "all") {
            preScores = rawData.map(r =>
                d3.sum(preCols.map(c => Number(r[c]) || 0))
            );
            postScores = rawData.map(r =>
                d3.sum(postCols.map(c => Number(r[c]) || 0))
            );
        } else {
            const qIndex = parseInt(selectedQuestion);
            preScores = rawData.map(r => Number(r[preCols[qIndex]]) || 0);
            postScores = rawData.map(r => Number(r[postCols[qIndex]]) || 0);
        }

        stats = computeStats(preScores, postScores);
    }

    function handleQuestionChange() {
        calculateStats();
    }

    function mean(arr) {
        return d3.mean(arr);
    }

    function std(arr) {
        const m = mean(arr);
        const variance = d3.mean(arr.map(x => (x - m) ** 2));
        return Math.sqrt(variance);
    }

    function pairedT(pre, post) {
        const diff = pre.map((v, i) => post[i] - v);
        const m = mean(diff);
        const sd = std(diff);
        if (sd === 0) return { t: 0, diff };
        const t = m / (sd / Math.sqrt(diff.length));
        return { t, diff };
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

    function getSignificanceLevel(t, df, p) {
        if (p < 0.001) return "p < 0.001 ***";
        if (p < 0.01) return "p < 0.01 **";
        if (p < 0.05) return "p < 0.05 *";
        if (p < 0.10) return "p < 0.10";
        return "p > 0.10 (n.s.)";
    }

    function cohenD(pre, post) {
        const diff = pre.map((v, i) => post[i] - v);
        const sd = std(diff);
        if (sd === 0) return 0;
        return mean(diff) / sd;
    }

    function getEffectSizeInterpretation(d) {
        const absD = Math.abs(d);
        if (absD < 0.2) return "negligible";
        if (absD < 0.5) return "small";
        if (absD < 0.8) return "medium";
        return "large";
    }

    function computeStats(pre, post) {
        if (pre.length !== post.length) {
            console.error("Sample sizes do not match");
            return null;
        }
        
        if (pre.length < 3) {
            console.warn("Sample size is very small, results may be unreliable");
        }
        
        const { t, diff } = pairedT(pre, post);
        const df = pre.length - 1;
        const p = pValueFromT(t, df);
        const sigLevel = getSignificanceLevel(t, df, p);
        const cohenDValue = cohenD(pre, post);
        const effectSize = getEffectSizeInterpretation(cohenDValue);

        return {
            n: pre.length,
            mean_pre: mean(pre),
            mean_post: mean(post),
            mean_diff: mean(diff),
            sd_pre: std(pre),
            sd_post: std(post),
            sd_diff: std(diff),
            t_value: t,
            df,
            p_value: p,
            significance: sigLevel,
            cohen_d: cohenDValue,
            effect_size: effectSize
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
    
    .select-row {
        margin-bottom: 20px;
        display: flex;
        align-items: center;
        gap: 12px;
    }
    
    label {
        font-size: 14px;
        font-weight: 500;
    }
    
    select {
        padding: 8px 12px;
        border-radius: 6px;
        border: 1px solid #ddd;
        font-size: 14px;
        background: white;
        min-width: 250px;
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
    
    .warning {
        background: #fff3cd;
        border: 1px solid #ffc107;
        padding: 10px;
        border-radius: 4px;
        margin-top: 10px;
        font-size: 13px;
    }
    
    .conclusion p {
        line-height: 1.6;
        font-size: 14px;
    }
</style>

{#if loading}
<div class="container">
    <p>Loading...</p>
</div>
{:else}
<div class="container">
    <!-- <h3>Pre/Post Quiz Statistical Analysis</h3> -->
    
    <div class="select-row">
        <label>Select Question:</label>
        <select bind:value={selectedQuestion} on:change={handleQuestionChange}>
            {#each questionOptions as option}
                <option value={option.value}>{option.label}</option>
            {/each}
        </select>
    </div>

    {#if stats.n < 10}
    <div class="warning">
        Warning: Sample size (n={stats.n}) is small. Statistical power may be limited and results should be interpreted with caution.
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
                    <td>Pre-test mean (SD)</td>
                    <td>{stats.mean_pre.toFixed(3)} ({stats.sd_pre.toFixed(3)})</td>
                    <td>-</td>
                </tr>
                <tr>
                    <td>Post-test mean (SD)</td>
                    <td>{stats.mean_post.toFixed(3)} ({stats.sd_post.toFixed(3)})</td>
                    <td>-</td>
                </tr>
                <tr>
                    <td>Mean difference (SD)</td>
                    <td>{stats.mean_diff.toFixed(3)} ({stats.sd_diff.toFixed(3)})</td>
                    <td>{stats.mean_diff > 0 ? 'Improvement' : stats.mean_diff < 0 ? 'Decline' : 'No change'}</td>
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
            </tbody>
        </table>
    </div>

    <div class="section conclusion">
        <h4>Interpretation</h4>
        <p>
            {#if stats.p_value < 0.05}
                The intervention shows statistically significant improvement in quiz scores 
                ({stats.significance}). The mean difference of {stats.mean_diff.toFixed(3)} 
                represents a {stats.effect_size} effect size (Cohen's d = {stats.cohen_d.toFixed(3)}).
                
                {#if stats.effect_size === "large"}
                    This suggests a substantial and practically meaningful improvement.
                {:else if stats.effect_size === "medium"}
                    This suggests a moderate and noticeable improvement.
                {:else if stats.effect_size === "small"}
                    While statistically significant, the practical significance is modest.
                {:else}
                    The effect size is minimal despite statistical significance, possibly due to large sample size.
                {/if}
            {:else if stats.p_value < 0.10}
                The improvement approaches statistical significance ({stats.significance}), 
                with a {stats.effect_size} effect size (Cohen's d = {stats.cohen_d.toFixed(3)}). 
                Results suggest a trend toward improvement but should be interpreted cautiously.
            {:else}
                The improvement is not statistically significant at conventional levels 
                ({stats.significance}). The effect size is {stats.effect_size} 
                (Cohen's d = {stats.cohen_d.toFixed(3)}). 
                
                {#if stats.n < 30}
                    Limited statistical power due to small sample size may have affected the ability to detect effects.
                {/if}
            {/if}
        </p>
    </div>
</div>
{/if}