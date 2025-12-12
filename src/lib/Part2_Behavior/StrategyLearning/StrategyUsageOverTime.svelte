<script lang="ts">
    import * as XLSX from "xlsx";
    import { onMount } from "svelte";

    let data = [];
    let usage = {
        level1: {},
        level2: {},
        level3: {}
    };

    function classifyStrategy(log: string) {
        if (!log) return "other";
        if (log.includes("sequential")) return "sequential";
        if (log.includes("single_agent")) return "single_agent";
        if (log.includes("voting")) return "voting";
        return "other";
    }

    onMount(async () => {
        const f = await fetch("/data/LogData.xlsx");
        const buf = await f.arrayBuffer();
        const workbook = XLSX.read(buf);

        data = workbook.SheetNames.flatMap(name => {
            const sheet = workbook.Sheets[name];
            const arr = XLSX.utils.sheet_to_json(sheet, { defval: null });

            return arr.map(r => ({
                participant: name,
                level: r.level,
                log: r.log,
                strategy: classifyStrategy(r.log)
            }));
        });

        computeUsage();
    });

    function computeUsage() {
        ["level1", "level2", "level3"].forEach(lvl => {
            usage[lvl] = { sequential: 0, single_agent: 0, voting: 0 };
        });

        data.forEach(d => {
            if (usage[d.level] && usage[d.level][d.strategy] !== undefined) {
                usage[d.level][d.strategy] += 1;
            }
        });
    }
</script>

<div class="usage">
    <!-- <h2> Strategy Usage Over Time</h2> -->

    <table>
        <thead>
            <tr>
                <th>Strategy</th>
                <th>Level 1</th>
                <th>Level 2</th>
                <th>Level 3</th>
            </tr>
        </thead>
        <tbody>
            {#each ["sequential","single_agent","voting"] as s}
            <tr>
                <td>{s}</td>
                <td>{usage.level1[s]}</td>
                <td>{usage.level2[s]}</td>
                <td>{usage.level3[s]}</td>
            </tr>
            {/each}
        </tbody>
    </table>
</div>

<style>
    .usage {
        padding: 20px;
        background: #fff;
        border-radius: 10px;
        border: 1px solid #ddd;
    }
    table {
        width: 100%;
        border-collapse: collapse;
    }
    th, td {
        padding: 8px 10px;
        border: 1px solid #ccc;
        text-align: center;
    }
</style>
