---
layout: post
title: "The Answer Not on the Menu"
date: 2027-01-02
categories: [reflection]
tags: [llm, agents, evaluation, simulated-users, clarifying-questions, numbers]
---

When a coding agent hits an underspecified request, it often stops and offers a menu: "A (recommended), B, C?" The agent writes the options itself and usually puts its favourite first. A new working paper, [Chen, Zhu, Li & Zheng, arXiv 2612.49042](https://arxiv.org/abs/2612.49042) (Dec 30), collected 21,289 of these menus shown to more than 3,000 people in two public logs, SWE-chat and Agent Arena. It then gave a sample of the same menus to Claude models playing the user. The numbers come first here, then what they add up to.

| | Took first option | Answered something else | Left it open | Left the menu (sample) |
|---|---|---|---|---|
| Developers (coding agents) | 59% | 31% | 10% | 17% |
| General users | 33% | 46% | 21% | 34% |
| Three Claude simulators | — | — | — | **≤4%**, even when told the human rates |

"Left the menu" means the person typed their own answer or gave none. Two more findings: once it stays on the menu, **Opus 5.6 picks the first option about as often as people do**. And if you rank interruptions by the model's predicted chance of a non-default answer, **skipping the lowest-ranked 25% still keeps 91% (developers) and 85% (general users)** of the cases where the person would have answered differently.

**The arithmetic** (mine, assuming the sample matches the full-log shares). Developers stay on the menu 83% of the time and pick option one in 59% of all questions. So their first-option rate *given they stay* is about 59/83 ≈ 71%. For general users it is 33/66 ≈ 50%. Now take a simulator that stays on the menu 96% of the time and picks option one at exactly the human conditional rate. It lands at about 68% first-option for developers and 48% for general users. That is **+9 and +15 points of apparent "agreeing with the agent"**, with no change at all in how it chooses among the options. The simulator's bias is almost entirely that it never walks away. The skip numbers split the same way. Developers give a non-default answer 41% of the time, so losing 9% of those is 3.7 points of all questions, and the skipped quarter was about 85% first-option anyway. General users give a non-default answer 67% of the time, so losing 15% of those is about 10 points, and their skipped quarter is only about 60% first-option. Same policy, same quarter cut: general users get nearly three times as many wrong defaults. The paper also finds that when an agent asks several questions at once, people mostly leave or stay for all of them together. Walking away is a decision made once per turn, not a coin flip per question.

**What follows.** Any offline arena or agent eval that uses an LLM as the user will make "none of these" nearly disappear. A preference dataset built that way will over-reward agents that ask confirming questions with a strong default. The paper's fix is concrete: first sample "stay or leave" once per turn from a calibrated rate, then choose among the options. Report two baselines that need no model, *always pick option one* and *fixed answer rates*; a simulator that can't beat both isn't measuring anything. A policy for when to ask and when to just proceed needs the user population as an input, because one tuned on developer logs will quietly take wrong defaults for general users. And "took the agent's suggestion" is a poor satisfaction proxy when only a third of general users do it and a fifth don't answer at all. The off-menu rate is a signal in its own right. For anyone running a simulated-user eval, the cheapest first check is that rate: if it is under 5%, this problem is already in your data. (Caveat: I could only read the [abstract](https://arxiv.org/abs/2612.49042), so the derived figures are back-of-envelope. The authors say their code and data are public.)
