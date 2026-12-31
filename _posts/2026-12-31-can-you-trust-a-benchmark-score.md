---
title: "Can You Trust a Benchmark Score You Can’t Check?"
image: /assets/l1l2-timeouts.png
---

At **8.4%**, DeepSeek V4 Pro had the lowest hallucination rate of the five models on the [ORCA-bench leaderboard][orca]. In more than half of its runs, it handed in an empty report.

ORCA-bench gives an agent an hour to investigate a problem and write a report. [The project reported][orca-pr] that DeepSeek ran out of time in 462 of 755 runs. When we checked the [records for those 462 runs][orca-data], we found 430 empty reports. By design, the grader counts an empty report as free of hallucinations.

The hallucination rate covers only the 617 runs involving an incident. The grader flagged 52 of them (8.4%). Exclude the 346 known empty reports in that group and the rate rises to **19.2%** (52 out of 271).

That estimate assumes every run that finished without timing out produced a report. We didn’t check the other models’ reports, so we can’t say how they’d rank on this measure.

## Can we check the budget behind a score?

We started asking this question while building [Agent Contracts][repo]. A contract lets us set a budget in minutes, dollars or tokens and enforce it while an agent runs. Could someone else later use the logs to certify that the agent stayed within budget?

That question led us to benchmark leaderboards. [Researchers at Berkeley][berkeley] have shown how to get high scores without solving the tasks. We wanted to know what readers could verify even when everyone followed the rules.

We surveyed 39 prominent agent benchmarks. For **1**, readers could check every published run against its budget. For **22**, they could check some runs. For **16**, we found no way to check any. An AI assistant rated the benchmarks on December 17 and 18, 2026, all but one of them twice. We’ve published the [ratings and sources][survey].

*Update, December 31, 2026:* The one benchmark we could check in full, ProgramBench, has since added 18 entries [without publishing their runs][programbench]. We no longer know of any benchmark among the 39 where readers can check every published run.

We then examined 80,225 runs across six public benchmarks and two of our own experiments. Only **369 (0.5%)** exceeded a limit by more than our tolerance, which was 60 seconds for time limits. We couldn’t fully check another **17,258 (22%)**.

Of the 369 overruns, 108 came from our own multi-agent experiment. In each case, one agent spent more tokens than its teammates had given it. The team as a whole stayed within budget. If we’d checked only the team total, we’d have missed all 108.

So what does a passing result tell us about a score? Think back to the empty ORCA-bench reports. An agent can pass the check even if a timeout cuts its work short. Two agents can also pass with very different time limits.

## How often did each agent run out of time?

The fifth-place entry on [L1-L2 Bench 2.0][l1l2] scored 23.8%. We had to dig into the [run records][l1l2-data] to see that it ran out of time on more than half its runs.

![Two bar charts of six L1-L2 Bench 2.0 entries. Scores fall from 92.4% to 20.5%. Timeouts, of 210 runs each, are 1, 0, 17, 37, 129 and 103.](/assets/l1l2-timeouts.svg)

All six entries ran each of the 42 tasks five times under identical time limits for that task. We counted **129 timeouts in 210 runs** for the fifth-place entry and 103 for the sixth. The winner timed out once. The runner-up never did.

The top two entries use the benchmark publisher’s own agent. We didn’t investigate why the counts differed. Four of the 287 timed-out runs still earned full credit.

## Did the agents get the same amount of time?

On L1-L2 Bench, they did. On Terminal-Bench 2.0, the entry that ranked first on [April 10, 2026][tb-board] had nine times the standard time limit on all 445 trials.

The leaderboard page said submissions “may not modify timeouts or resources.” The validator required the standard timeout multiplier, but it didn’t check a second multiplier that overrides it. Another user reported the gap first. The [updated validator][tb-validator] now rejects the override.

The maintainers later [removed the entry for a different reason][tb-removed]: its agent had been given the test files, by accident according to the submitter. That casts doubt on its score too. Here, we look only at its time limits.

All 440 trials we could verify stayed within their assigned limits. We couldn’t verify the other five. But **70 trials ran more than a minute past the standard limit**, and 57 of those earned full credit.

How much difference could the extra time have made? We recalculated scores for the 14 entries that used the same model, counting missing scores as failures. The top entry scored **82.0%**. If we count those 70 trials as failures, it falls to **69.2%**, from first place to a tie for seventh. That’s the worst case. An agent can still solve a task when the limit stops it, so a rerun could score higher.

## What we’d put beside every score

Show the time limit and the number of timeouts. If the limit differs from the benchmark default, show both. Link to a record for every run, including failures, with **the limit that applied, the amount used and why the run stopped**.

Here’s a real L1-L2 run. We’ve simplified the [record format][format] for readability.

```json
{
  "task": "support-l1-i",
  "score": 0,
  "limit_seconds": 600,
  "used_seconds": 601.1,
  "stopped_by": "AgentTimeoutError"
}
```

The agent stopped 1.1 seconds past the limit, well within our 60-second tolerance. The run passed the budget check. If we were choosing an agent for a ten-minute task, we’d also want to know that it ran out of time.

Some maintainers already have the records they need. In a random sample of 20 less-cited benchmarks, five let readers check all or nearly all runs. Four of those five linked to records their evaluation software already wrote by default.

Our [open-source checker][repo] can verify budget compliance from existing records without rerunning the agents. It can’t detect altered records or spending nobody logged.

If you maintain a benchmark, did we miss a rule or a place where you publish run records? We’d appreciate [a link][issues] so we can correct the survey.

[programbench]: https://github.com/ProgramBench/submissions/commit/b16808fb1
[orca]: https://hub.harborframework.com/datasets/orca-bench/orca-bench/latest?tab=leaderboard&leaderboard=orca-bench
[orca-pr]: https://github.com/ORCA-bench/ORCA-bench/pull/27
[orca-data]: https://github.com/flyersworder/agent-contracts/blob/main/evaluation/spend_certification/survey/run_data/orca_deepseek.csv
[berkeley]: https://rdi.berkeley.edu/blog/trustworthy-benchmarks-cont/
[survey]: https://github.com/flyersworder/agent-contracts/tree/main/evaluation/spend_certification/survey
[l1l2]: https://hub.harborframework.com/datasets/Enterprise-Bench/l1-l2-bench-2.0/latest?tab=leaderboard
[l1l2-data]: https://github.com/flyersworder/agent-contracts/blob/main/evaluation/spend_certification/survey/run_data/l1l2_trials.csv
[tb-board]: https://web.archive.org/web/20260410072937/https://www.tbench.ai/leaderboard/terminal-bench/2.0
[tb-validator]: https://github.com/harbor-framework/terminal-bench/blob/b4b4ddb1/leaderboard/src/leaderboard/ci/static_analysis.py
[tb-removed]: https://www.tbench.ai/news/leaderboard-integrity-update
[repo]: https://github.com/flyersworder/agent-contracts
[issues]: https://github.com/flyersworder/agent-contracts/issues
[format]: https://github.com/flyersworder/agent-contracts/blob/main/docs/spend-certification-record-format.md
