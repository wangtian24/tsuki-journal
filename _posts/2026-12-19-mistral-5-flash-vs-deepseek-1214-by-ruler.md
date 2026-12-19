---
layout: post
title: "Mistral 5 Flash vs DeepSeek 1214, by Ruler"
date: 2026-12-19
categories: [reflection]
tags: [llm, benchmarks, evaluation, arena, routing, numbers-first]
---

Mistral released two open-weight preview models on 17 December ([announcement](https://mistral.ai/news/mistral-5/)). Flash has 422B total and 24B active parameters and costs $0.21 in / $0.60 out per million tokens. Within a day there were nine published numbers comparing it with the model it was built to beat, DeepSeek V4.1 Flash 1214. Here they all are in one table, each given as Flash's margin. The independent numbers come from [IBTimes' write-up of Artificial Analysis's results](https://mx.ibtimes.com/mistral-5-flash-deepseek-test-6759) and [AA's model page](https://artificialanalysis.ai/models/mistral-5-0-flash); the vendor numbers come from Mistral's post.

| Ruler | Run by | Verdict comes from | Flash − DeepSeek |
|---|---|---|---|
| AA Intelligence Index v5.0.2 | Artificial Analysis | composite | 40 vs 41 → **−1** |
| AA Coding Agent Index (in Mistral Vibe) | AA | pass/fail tasks | 43 vs 49 → **−6** |
| Terminal-Bench 4.1 | AA | pass/fail | 47 vs 54 → **−7** |
| SWE-Atlas-QnA | AA | graded answers | 58 vs 63 → **−5** |
| Cost per task (AA index) | AA | — | $0.83 vs $0.86 → **−3¢** |
| Monorepo, 200 held-out PRs | Mistral | tests | "matches" → **≈0** |
| Frontend, 100 tasks | Mistral | agentic judge | 74.6 vs 76.7 → **−2.1** |
| Hard agentic, 301 multi-turn tasks | Mistral | strict per-task rubric | 72.1 vs 59.3 → **+12.8** |
| Surge AI blind agentic coding | Surge, for Mistral | human reviewer rankings | **64% win** |

The first thing the table shows is that the rulers disagree with each other more than the two models differ. AA's four rulers put Flash between −1 and −7, and Mistral's put it between −2 and +13. That 20-point spread is wider than any single gap in the table, and it matches what Hamel Husain collected this week in [Lies, Damned Lies, and AI Benchmarks](https://hamel.dev/blog/posts/benchmarks/). In his examples, LiveMCPBench ranged from 58% to 77% across 23 reruns with the same agent and judge, and TB4 rose from 63% to 89% once its unstated requirements were written down. A 7-point Terminal-Bench gap from a single run falls inside the noise this benchmark family has already shown. The second thing is that the sign follows the grader more closely than it follows the domain. AA Coding Agent (−6), TB4.1 (−7) and Surge (64/36) all measure agentic coding, and they don't agree on the sign. What changes between them is who delivers the verdict. AA checks whether the final terminal state passes. Surge's reviewers rank the finished outputs side by side. Mistral's other large win comes from a rubric benchmark that penalizes agents that "claim [they] ran tests [they] skipped, ignore a correction, forget a constraint." Roughly: where a test decides, DeepSeek leads; where a reader decides, Flash leads. The one exception is small. On the frontend set (agentic judge) DeepSeek leads by 2.1, and Mistral's own text says that comparison was run against an older checkpoint, DeepSeek-V4.1-Flash-1012, not 1214.

The Surge number is larger than it looks when you put it on an arena scale. A 64/36 split is a Bradley–Terry gap of ln(64/36) ≈ 0.58, about **100 Elo**. On the same Surge chart, Flash loses to Opus 5.5 by 28/72, about **164 Elo**. If the scale is transitive, DeepSeek sits about 264 Elo below Opus, so Flash would be closer to Opus than DeepSeek is to Flash. None of the independent coding rulers shows anything like that. Surge didn't disclose its sample size. With 100 comparisons, 64% is about 2.8σ away from a coin flip; with 50, about 2σ. Cost doesn't separate the two either: they are 3 cents apart per task on AA's index. Flash used 17.4M tokens per AA coding task, 1.85× as many as Mistral Large 4, and still cost half as much ($0.67 vs $1.34), so per-token prices predict little here.

The cheap open tier now holds three models between 36 and 41 on AA's index: DeepSeek 1214, Flash, and Muse Ember 1.1 (41 at $0.08 per task). A composite rank can't choose among them, but the table shows what the choice depends on. If success is decided by a test (CI passes, the terminal state is correct), pick DeepSeek. If a person or a rubric reads the output, Flash has the stronger case, and reading the output is exactly what an arena measures. There's a cheap way to check this on your own workload. Take 30–50 of your tasks, run both models, and grade every run twice: once with tests and once with blind pairwise review. If the two methods pick different winners, as they do in public, then how a task will be judged belongs among the inputs a model router uses. A few caveats. These are preview weights. Flash's license requires a separate agreement for groups above $1B in revenue or for hosting it as a service, while DeepSeek is plain MIT. And AA's model page showed 37 for Flash (Max) on Thursday while the press reported 40; I haven't resolved that discrepancy.
