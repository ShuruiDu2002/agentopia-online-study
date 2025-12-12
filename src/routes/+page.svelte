<script>
    // ------------------------------
    // Part 1 - Pre/Post Quiz

    import QuizComparison from "$lib/Part1_Survey/PrePostQuiz/QuizComparison.svelte";
    import ScoreImprovement from "$lib/Part1_Survey/PrePostQuiz/ScoreImprovement.svelte";
    import ParticipantImprovement from "$lib/Part1_Survey/PrePostQuiz/ParticipantImprovement.svelte";
    import LikertChart from "$lib/Part1_Survey/SubjectiveRatings/LikertChart.svelte";
    import ScoreStatistics from "$lib/Part1_Survey/PrePostQuiz/ScoreStatistics.svelte";
    
    // ------------------------------
    // Part 2 - Behavior (General)

    // Interaction Overview
    import LogOverview from "$lib/Part2_Behavior/Interaction Overview/LogOverview.svelte";
    import ActionCountPerLevel from "$lib/Part2_Behavior/Interaction Overview/ActionCountPerLevel.svelte";

    // Strategy Learning
    import StrategyUsageOverTime from "$lib/Part2_Behavior/StrategyLearning/StrategyUsageOverTime.svelte";
    import StatsReport_Strategy from "$lib/Part2_Behavior/StrategyLearning/StatsReport_Strategy.svelte";
    import StrategySwitchingRate from "$lib/Part2_Behavior/StrategyLearning/StrategySwitchingRate.svelte";

    // Learning Efficiency
    import AttemptsOverview from "$lib/Part2_Behavior/LearningEfficiency/AttemptsOverview.svelte";
    import StrategyEffectiveness from "$lib/Part2_Behavior/LearningEfficiency/StrategyEffectiveness.svelte";
    import StatsReport_Learning from "$lib/Part2_Behavior/LearningEfficiency/StatsReport_Learning.svelte";

    /* ===========================
         Expand/Collapse All
    ============================ */
    let expandAll = false;

    function toggleAll() {
        expandAll = !expandAll;
        const allDetails = document.querySelectorAll("details.section");
        allDetails.forEach(d => (d.open = expandAll));
    }
</script>

<div class="page">

    <!-- ========== Top Control Button ========== -->
    <div class="top-controls">
        <button on:click={toggleAll}>
            {expandAll ? "➖ Collapse All" : "➕ Expand All"}
        </button>
    </div>

    <!-- ============================
          PART 1: Survey Results
    ============================ -->
    <h1 class="part-title"> Part 1 — Survey Results</h1>

    <!-- --- Pre/Post Knowledge Quiz --- -->
    <details class="section">
        <summary>A. Pre/Post Knowledge Quiz</summary>

        <section class="card">
            <h3 class="viz-title"> Per Question Comparison</h3>
            <QuizComparison />
        </section>

        <section class="card">
            <h3 class="viz-title"> Average Score Improvement</h3>
            <ScoreImprovement />
        </section>

        <!-- <section class="card">
            <h3 class="viz-title"> Score Changes per Participant</h3>
            <ParticipantImprovement />
        </section> -->

        <section class="card">
            <h3 class="viz-title"> Statistical Significance Report</h3>
            <ScoreStatistics />
        </section>
        
    </details>

    <!-- --- Subjective Ratings --- -->
    <details class="section">
        <summary>B. Subjective User Ratings</summary>

        <section class="card">
            <h3 class="viz-title"> Subjective User Ratings (Likert Scale)</h3>
            <LikertChart />
        </section>

    </details>

    <!-- ============================
          PART 2: Behavioral Analysis
    ============================ -->
    <h1 class="part-title"> Part 2 — Behavioral Analysis</h1>

    <!-- --- Interaction Overview --- -->
    <details class="section" open>
        <summary>Interaction Overview</summary>

        <section class="card">
            <h3 class="viz-title">Log Data Summary</h3>
            <LogOverview />
        </section>

        <section class="card">
            <h3 class="viz-title">2. Action Count per Level</h3>
            <ActionCountPerLevel />
        </section>

    </details>

    <!-- Strategy Learning -->
    <details class="section">
        <summary>Strategy Learning</summary>

        <section class="card">
            <h3 class="viz-title">Strategy Usage Across Levels</h3>
            <StrategyUsageOverTime />
        </section>

        <section class="card">
            <h3 class="viz-title">Strategy Switching Rate (Level 1 → Level 2)</h3>
            <StrategySwitchingRate />
        </section>

        <section class="card">
            <h3 class="viz-title">Statistical Significance Report</h3>
            <StatsReport_Strategy />
        </section>

    </details>

    <!-- Learning Efficiency -->
    <details class="section">
        <summary>Learning Efficiency</summary>

        <section class="card">
            <h3 class="viz-title">Attempts Required per Level</h3>
            <p class="desc">Lower attempts in Level 2 suggests learning efficiency improvement</p>
            <AttemptsOverview />
        </section>
        
        <!-- <section class="card">
            <h3 class="viz-title">Strategy Effectiveness (Score by Strategy)</h3>
            <p class="desc">Average scores by strategy choice (all levels combined)</p>
            <StrategyEffectiveness />
        </section> -->
        
        <section class="card">
            <h3 class="viz-title">Statistical Significance Report</h3>
            <p class="desc">Paired t-test comparing attempts needed for Level 1 vs Level 2</p>
            <StatsReport_Learning />
        </section>

    </details>

</div>

<style>
    .page {
        max-width: 1200px;
        margin: auto;
        padding: 20px 30px;
        display: flex;
        flex-direction: column;
        gap: 40px;
    }

    .top-controls {
        display: flex;
        justify-content: flex-end;
        margin-bottom: 20px;
    }

    .top-controls button {
        background: #4e79a7;
        color: white;
        border: none;
        padding: 10px 18px;
        border-radius: 8px;
        cursor: pointer;
        transition: 0.2s;
    }

    .top-controls button:hover {
        background: #395d7a;
    }

    details.section {
        background: #f7f9fc;
        padding: 18px 22px;
        border-radius: 12px;
        border: 2px solid #e3eaf3;
    }

    details.section summary {
        font-size: 22px;
        font-weight: 600;
        cursor: pointer;
    }

    details.section[open] {
        background: #ffffff;
        border-color: #bcd4f0;
    }

    .card {
        background: white;
        padding: 28px;
        margin-top: 20px;
        border-radius: 16px;
        box-shadow: 0 6px 18px rgba(0,0,0,0.08);
        border: 1px solid #eee;
    }

    .viz-title {
        font-size: 18px;
        font-weight: 600;
        margin-bottom: 8px;
    }

    .placeholder {
        background: #fafafa;
        padding: 40px;
        border-radius: 12px;
        border: 2px dashed #ccc;
        text-align: center;
    }

    .desc {
        color: #666;
        font-size: 13px;
        margin-bottom: 20px;
    }
</style>
