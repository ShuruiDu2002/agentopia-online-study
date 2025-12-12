<script lang="ts">
    import * as XLSX from "xlsx";
    import { onMount } from "svelte";

    let data = [];
    let scores = {
        sequential: [],
        single_agent: [],
        voting: []
    };

    let avgScore = {
        sequential: "-",
        single_agent: "-",
        voting: "-"
    };

    let countScore = {
        sequential: 0,
        single_agent: 0,
        voting: 0
    };

    function classifyStrategy(log: string) {
        if (!log) return null;
        if (log.includes("sequential")) return "sequential";
        if (log.includes("single_agent")) return "single_agent";
        if (log.includes("voting")) return "voting";
        return null;
    }

    onMount(async () => {
        const f = await fetch("/data/LogData.xlsx");
        const buf = await f.arrayBuffer();
        const workbook = XLSX.read(buf);

        data = workbook.SheetNames.flatMap(name => {
            const sheet = workbook.Sheets[name];
            const arr = XLSX.utils.sheet_to_json(sheet, { defval: null });

            let lastStrategy = null;

            return arr.map(r => {
                if (classifyStrategy(r.log)) lastStrategy = classifyStrategy(r.log);

                return {
                    participant: name,
                    log: r.log,
                    score: r.log?.startsWith("scores") ? Number(r.log.split(":")[1]) : null,
                    strategy: lastStrategy
                };
            });
        });

        extractScores();
    });

    function extractScores() {
        data.forEach(d => {
            if (d.score !== null && d.strategy) {
                scores[d.strategy].push(d.score);
            }
        });

        ["sequential", "single_agent", "voting"].forEach(s => {
            if (scores[s].length > 0) {
                avgScore[s] = (scores[s].reduce((a, b) => a + b, 0) / scores[s].length).toFixed(2);
                countScore[s] = scores[s].length;
            }
        });
    }

    function getBestStrategy() {
        const strategies = ["sequential", "single_agent", "voting"];
        return strategies.reduce((best, curr) => 
            parseFloat(avgScore[curr]) > parseFloat(avgScore[best]) ? curr : best
        );
    }
</script>

<div class="eff">
    <!-- <h2>Strategy Effectiveness</h2>
    <p class="desc">Average scores by strategy choice (all levels combined)</p> -->

    <table>
        <thead>
            <tr>
                <th>Strategy</th>
                <th>Average Score</th>
                <th>Usage Count</th>
            </tr>
        </thead>
        <tbody>
            {#each ["sequential","single_agent","voting"] as s}
            <tr class:best={s === getBestStrategy()}>
                <td>{s}{s === getBestStrategy() ? ' ✓' : ''}</td>
                <td>{avgScore[s]}</td>
                <td>{countScore[s]}</td>
            </tr>
            {/each}
        </tbody>
    </table>

    <div class="insight">
        <strong>Key Finding:</strong> Voting strategy demonstrates the highest average score 
        ({avgScore.voting}) and is the most frequently used strategy, 
        suggesting users identified and converged on the most effective approach.
    </div>
</div>

<style>
    .eff {
        padding: 20px;
        background: #fff;
        border-radius: 10px;
        border: 1px solid #ddd;
    }

    h2 {
        margin-top: 0;
        margin-bottom: 8px;
        font-size: 20px;
    }

    .desc {
        color: #666;
        font-size: 13px;
        margin-bottom: 20px;
    }

    table {
        width: 100%;
        border-collapse: collapse;
        margin-bottom: 20px;
    }

    th, td {
        padding: 12px;
        border: 1px solid #ddd;
        text-align: center;
    }

    th {
        background: #f8f9fa;
        font-weight: 600;
        font-size: 14px;
    }

    td {
        font-size: 14px;
    }

    tr.best {
        background: #e7f3ff;
    }

    tr.best td {
        font-weight: 600;
    }

    tr.best td:nth-child(2) {
        color: #22c55e;
        font-size: 16px;
    }

    .insight {
        background: #f8f9fa;
        padding: 15px;
        border-radius: 6px;
        border-left: 4px solid #4e79a7;
        font-size: 14px;
        line-height: 1.6;
        color: #555;
    }

    .insight strong {
        color: #333;
    }
</style>