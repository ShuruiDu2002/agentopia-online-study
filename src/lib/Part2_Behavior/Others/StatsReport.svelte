<script lang="ts">
    import { onMount } from "svelte";
    import * as XLSX from "xlsx";

    // ---- Internal data ----
    let results: any = null;
    let loading = true;

    onMount(async () => {
        const f = await fetch("/data/LogData.xlsx");
        const buf = await f.arrayBuffer();
        const wb = XLSX.read(buf);

        // Parse logs per sheet
        const durations: Record<string, { level1?: number; level2?: number }> = {};

        wb.SheetNames.forEach(name => {
            const sheet = XLSX.utils.sheet_to_json(wb.Sheets[name], { defval: null });
            const rows = sheet.map((r: any) => ({
                time: Number(r.time),
                level: String(r.level),
                log: String(r.log || "")
            })).filter(r => !isNaN(r.time));

            const byLevel = new Map<string, any[]>();
            rows.forEach(r => {
                if (!byLevel.has(r.level)) byLevel.set(r.level, []);
                byLevel.get(r.level).push(r);
            });

            durations[name] = {};

            ["level1", "level2"].forEach(level => {
                const grp = byLevel.get(level);
                if (!grp) return;

                grp.sort((a, b) => a.time - b.time);

                let start = grp[0].time;
                let end = grp[grp.length - 1].time;

                const nextClick = grp.find(r => r.log.toLowerCase().includes("next"));
                if (nextClick) end = nextClick.time;

                durations[name][level] = end - start;
            });
        });

        // Build paired dataset
        const level1 = [];
        const level2 = [];

        Object.values(durations).forEach(d => {
            if (d.level1 != null && d.level2 != null) {
                level1.push(d.level1);
                level2.push(d.level2);
            }
        });

        results = runStatistics(level1, level2);
        loading = false;
    });

    // ===========================================================
    // Math Helpers
    // ===========================================================

    function mean(arr: number[]) {
        return arr.reduce((a, b) => a + b, 0) / arr.length;
    }

    function std(arr: number[]) {
        const m = mean(arr);
        return Math.sqrt(arr.reduce((s, v) => s + (v - m) ** 2, 0) / (arr.length - 1));
    }

    // ===========================================================
    // Paired t-test
    // ===========================================================
    function pairedTTest(a: number[], b: number[]) {
        const diff = a.map((v, i) => v - b[i]);
        const md = mean(diff);
        const sd = std(diff);
        const se = sd / Math.sqrt(diff.length);
        const t = md / se;

        // Approx p-value (two-tailed normal approx)
        const p = 2 * (1 - normalCDF(Math.abs(t)));

        return { t, p };
    }

    // Standard normal CDF
    function normalCDF(x: number) {
        return (1 + erf(x / Math.sqrt(2))) / 2;
    }

    function erf(x: number) {
        const sign = x < 0 ? -1 : 1;
        x = Math.abs(x);

        // Abramowitz-Stegun
        const a1 =  0.254829592;
        const a2 = -0.284496736;
        const a3 =  1.421413741;
        const a4 = -1.453152027;
        const a5 =  1.061405429;
        const p  =  0.3275911;

        const t = 1 / (1 + p * x);
        const y = 1 - (((((a5*t + a4)*t) + a3)*t + a2)*t + a1) * t * Math.exp(-x*x);

        return sign * y;
    }

    // ===========================================================
    // Wilcoxon signed-rank test
    // ===========================================================
    function wilcoxonSignedRank(a: number[], b: number[]) {
        const diffs = a.map((v, i) => v - b[i]).filter(d => d !== 0);

        const ranks = diffs
            .map((d, i) => ({ d, abs: Math.abs(d), i }))
            .sort((x, y) => x.abs - y.abs);

        ranks.forEach((r, idx) => (r.rank = idx + 1));

        const Wpos = ranks.filter(r => r.d > 0).reduce((s, r) => s + r.rank, 0);
        const Wneg = ranks.filter(r => r.d < 0).reduce((s, r) => s + r.rank, 0);
        const W = Math.min(Wpos, Wneg);

        const n = ranks.length;
        const meanW = n * (n + 1) / 4;
        const sdW = Math.sqrt(n * (n + 1) * (2 * n + 1) / 24);

        const z = (W - meanW) / sdW;
        const p = 2 * (1 - normalCDF(Math.abs(z)));

        return { W, p };
    }

    // ===========================================================
    // Sign Test
    // ===========================================================
    function signTest(a: number[], b: number[]) {
        let improved = 0;
        a.forEach((v, i) => {
            if (v < b[i]) improved++; // level1 > level2 means faster
        });

        const n = a.length;
        const p = binomialTest(improved, n, 0.5);

        return { improved, total: n, p };
    }

    function binomialTest(k: number, n: number, p0: number) {
        // Two-tailed binomial test approx using normal
        const phat = k / n;
        const z = (phat - p0) / Math.sqrt(p0 * (1 - p0) / n);
        return 2 * (1 - normalCDF(Math.abs(z)));
    }

    // ===========================================================
    // Cohen d
    // ===========================================================
    function cohenD(a: number[], b: number[]) {
        const diff = a.map((v, i) => v - b[i]);
        return mean(diff) / std(diff);
    }

    // ===========================================================
    // Full Statistics Runner
    // ===========================================================
    function runStatistics(level1: number[], level2: number[]) {
        const ttest = pairedTTest(level1, level2);
        const wil = wilcoxonSignedRank(level1, level2);
        const sign = signTest(level1, level2);
        const d = cohenD(level1, level2);

        return { ttest, wil, sign, d };
    }
</script>

{#if loading}
    <p>Computing statistical tests...</p>
{:else}
    <div class="report">
        <h2> Statistical Significance Report (Level1 → Level2)</h2>

        <p><b>Paired t-test:</b> t = {results.ttest.t.toFixed(3)}, p = {results.ttest.p.toFixed(4)}</p>
        <p><b>Wilcoxon signed-rank test:</b> W = {results.wil.W.toFixed(3)}, p = {results.wil.p.toFixed(4)}</p>
        <p><b>Sign test:</b> improved = {results.sign.improved}/{results.sign.total}, p = {results.sign.p.toFixed(4)}</p>
        <p><b>Cohen's d:</b> d = {results.d.toFixed(3)}</p>

        <h3>Interpretation</h3>
        <p>
            {#if results.ttest.p < 0.05}
                ✔ The improvement from Level1 to Level2 is <b>statistically significant</b> (paired t-test).
            {:else}
                ✖ No significant difference found via paired t-test.
            {/if}
        </p>

        <p>
            {#if results.wil.p < 0.05}
                ✔ The improvement is significant according to the <b>Wilcoxon test</b>.
            {:else}
                ✖ Wilcoxon test did not detect significant improvement.
            {/if}
        </p>

        <p>
            {#if results.sign.p < 0.05}
                ✔ The improvement direction is significant by <b>Sign test</b>.
            {:else}
                ✖ Sign test also suggests no reliable directional change.
            {/if}
        </p>

        <p>
            Effect size (Cohen's d) indicates:
            {#if Math.abs(results.d) < 0.2}
                <b>Small effect</b>
            {:else if Math.abs(results.d) < 0.5}
                <b>Medium effect</b>
            {:else}
                <b>Large effect</b>
            {/if}
        </p>
    </div>
{/if}

<style>
.report {
    background: white;
    padding: 25px;
    border-radius: 12px;
    border: 1px solid #eee;
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.06);
}
</style>