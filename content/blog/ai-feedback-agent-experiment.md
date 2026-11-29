---
title: "Does an AI reviewer make an AI coding team better? I ran the experiment"
description: "I had a team of AI agents build the same app six times, with and without an independent reviewer in the loop, and measured what changed. The reviewer was cheap. It also didn't help, and the reason is worth knowing."
date: "2026-11-29"
cover: "/blog/ai-feedback-agent-experiment/cover.png"
coverAlt: "Title card reading 'Does an AI reviewer make an AI coding team better?' next to a screenshot of a finance dashboard and a diagram of a feedback loop from the app back to the orchestrator"
coverCaption: "The setup: an orchestrator, three builders, and in half the runs a reviewer that feeds problems back."
---

Anyone who has studied control systems knows the difference between an open loop and a closed loop. An open-loop system does what it was told and hopes for the best. A closed-loop system measures its own output, compares it with what it wanted, and corrects the error. A thermostat is closed loop. A toaster with a timer is not.

Most AI coding setups I see today are open loop. You give an orchestrating agent a task, it splits the work between sub-agents, they write code, and whatever comes out is the result. The agents do check their own work, but they're grading their own homework.

So I wanted to know what happens if you add a sensor: a separate agent whose only job is to look at what the team built, compare it with the spec, and send the errors back to the orchestrator. Does the software actually get better? And what does it cost?

I ran it as a proper experiment, and the answer surprised me.

## What other people have already found

This isn't a new question, so I looked at the research before building anything.

The strongest result is a 2023 paper from Google DeepMind, [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798). When a model is asked to review its own answer with no outside information, it usually doesn't improve and sometimes gets worse. Feedback helps when it comes from outside the model, like test results or tool output. That's the argument for a separate reviewer.

A 2025 study from UC Berkeley, [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657), went through more than 1,600 traces from seven multi-agent frameworks. Gains over a single agent were often small, and one of the three main families of failure was task verification: nobody properly checks the work before it's called done.

Smaller studies point the same way. [AgentCoder](https://arxiv.org/abs/2312.13010) added a separate test-running agent to a programmer agent and raised pass rates on HumanEval from 61.0% to 64.6%. Anthropic's [Building effective agents](https://www.anthropic.com/research/building-effective-agents) describes this exact shape as two patterns: orchestrator-workers, and evaluator-optimizer, where one model produces and another critiques in a loop.

What I couldn't find was a controlled comparison on a whole application, where a team of agents builds frontend, backend and tests together, and the only difference between the two setups is the reviewer.

## The setup

The app was Ledgerly, a personal finance and expense tracker. I actually needed one, which helped. It has a React frontend, an Express API with SQLite, transactions with filters, pagination and CSV export, categories, monthly budgets, and a dashboard with charts. Big enough to go wrong in interesting ways, small enough for agents to build in about an hour.

Both setups used the same team:

- **Orchestrator:** Claude Opus 5.5. It plans, splits the work and checks results, but it isn't allowed to write app code.
- **Builders:** three Claude Sonnet 5.5 sub-agents (backend, frontend and QA) working in parallel.

In the closed-loop setup there was one more agent, the **reviewer**. It ran on Sonnet 5.5, the same model as the builders, on purpose. If the reviewer had been a stronger model, any improvement could just be the stronger model. With the same model, any difference comes from the structure: a fresh context, independence, and evidence-based reports.

![Diagram of both setups. The spec goes to the orchestrator, then to three builders, then to the app. In the closed loop, a reviewer measures the app and reports errors back to the orchestrator.](/blog/ai-feedback-agent-experiment/loop.png "Both setups share the top row. Only the closed loop has the reviewer.")

The reviewer could read the code, build it, run the tests, call the live API and take screenshots. It could not edit anything. Each round it wrote a report ranking problems as blocker, major, minor or nit, with evidence, and a verdict: PASS or REVISE. The orchestrator fixed what it accepted, and the reviewer looked again. The loop stopped on a PASS (no blockers or majors), after 8 rounds, or if two rounds in a row didn't reduce the serious issues.

Each setup ran three times, each in a fresh session in its own git worktree, alternating A, B, A, B, A, B so that nothing that changed over the day favoured one side.

## Keeping it honest

I wanted to post about this, which is exactly when it's tempting to nudge results. So I fixed everything before the first run and committed it publicly:

- **Hidden tests.** I wrote 110 Playwright tests from the spec: 68 for the API, 12 for the UI contract and 30 end-to-end, covering user flows, mobile layout and accessibility. They lived outside the repository while the agents worked, and I committed their SHA-256 hash, so anyone can check they weren't edited after the results came in.
- **A blind judge.** A separate Opus 5.5 agent scored anonymised copies of the six apps on an 8-part rubric (visual design, responsiveness, UX states, frontend and backend architecture, validation, test quality, docs) without knowing which setup built which.
- **Every token counted.** Cost comes from the session transcripts, including every sub-agent, priced at API rates.
- **Rules written in advance.** Hypotheses, metrics and analysis rules were committed and tagged before any run. Anything I changed afterwards is listed as a deviation in the repo.

My predictions were that the reviewer would produce more correct apps (H1), better-quality code (H2), and cost more (H3).

## What came out

Here are two of the six apps. They're all decent. Honestly better than I expected from an hour of unattended work.

![Two dashboard screenshots side by side. Left, built without a reviewer: income, expenses and net cards, a spending donut, budget progress bars and an income-versus-expenses bar chart. Right, built with a reviewer: a very similar dashboard with slightly different styling.](/blog/ai-feedback-agent-experiment/apps.png "Left: built without a reviewer. Right: built with one. Same spec, same models.")

Then the numbers.

![Two dot plots. Hidden tests passed: no reviewer averages 99.1%, with reviewer 97.9%. Blind judge score: no reviewer averages 4.25, with reviewer 4.04. The ranges overlap in both.](/blog/ai-feedback-agent-experiment/results.png "Each dot is one run. The white tick is the average.")

| Average of 3 runs | No reviewer | With reviewer |
|---|---|---|
| Hidden tests passed | 99.1% | 97.9% |
| Blind judge score (out of 5) | 4.25 | 4.04 |
| Lint warnings (shared config) | 29 | 24.7 |
| Serious accessibility violations | 0 | 2.3 |
| Cost per run | $8.80 | $8.46 |
| Time per run | 52 min | 88 min |

With three runs per side I'm not going to claim statistical significance. My rule, set in advance, was that a difference counts as clear only when the two ranges don't overlap at all. By that rule:

- **H1 (more correct): not supported.** If anything it went the other way.
- **H2 (better quality): not supported.** The judge slightly preferred the apps built without review, and the lint numbers slightly favoured the reviewed ones. All of it overlaps.
- **H3 (costs more): half right.** The reviewer cost about $0.18 a run, roughly 2% of the total, and the reviewed runs weren't more expensive overall. They did take longer.

![Two dot plots. Cost per run: no reviewer averages $8.80, with reviewer $8.46. Wall-clock time: no reviewer averages 52 minutes, with reviewer 88 minutes.](/blog/ai-feedback-agent-experiment/cost.png "One reviewed run includes about 22 minutes of a frozen machine and a reboot.")

The only clear difference was accessibility, and it went against the reviewer. None of the three apps built without a reviewer had a serious accessibility violation. All three reviewed apps did.

## Why the loop didn't help

This is the part I keep thinking about.

In all three closed-loop runs, the reviewer returned PASS on its very first look. Zero blockers, zero majors. So the loop never really looped. It wasn't lazy, either. I read the transcripts. Each review ran the full procedure: type check, lint, build, both test suites, dozens of live API calls, a check that every required test ID was in the UI, and screenshots at desktop and phone size. What it found was real but minor: a 630 kB JavaScript bundle that should be split, noisy test output, and my favourite, a grammar slip in an error message that said "A expense category".

The problem was what it checked. Everything on its list was something the builders had already got right. All six apps, with or without review, passed every one of the 68 API tests and all 12 UI contract tests. The orchestrator was already good at this layer, so the reviewer measured zero error and signed off.

The failures the hidden tests found were somewhere else. Chart graphics that screen readers can't describe. Pages wider than a phone screen. An ARIA attribute on an element that isn't allowed to have it. And in every review report, under "Not verified", the reviewer had listed exactly those areas: accessibility, keyboard use, interactive flows, and in one run the very page that later failed the mobile test.

![Two columns. What the reviewer checked: type errors and lint, the build, the team's own tests, live calls to every API endpoint, screenshots. What actually broke: charts screen readers can't describe, pages wider than a phone screen, a misused ARIA attribute.](/blog/ai-feedback-agent-experiment/blindspot.png "The reviewer was right about everything it measured.")

In control terms, the sensor measured the variables the plant was already regulating. It read zero error, so the controller did nothing, while the variables nobody measured drifted the same way they do in an open loop. A feedback loop is only as good as its sensor. That's obvious when it's a thermostat. It's easy to forget when the sensor is a language model that sounds thorough.

I don't know yet why the reviewed apps had more accessibility issues rather than the same number. With three runs each, it could easily be chance. I'd rather say that than invent a story.

## What I'm not claiming

- **The sample is small.** Three runs per setup, one app, one pair of models. This is a well-controlled anecdote, not a law.
- **The task may have been too easy.** Every app passed every API and contract test, so the main metric only had room to move on 30 end-to-end tests. A harder spec might separate the two setups.
- **The baseline was strong.** The orchestrator without a reviewer still had a QA agent and checked builds and tests itself. Against a sloppier baseline, a reviewer might look much better.
- **The judge wasn't perfectly independent.** It could see each app's automated metrics, including the hidden-test pass rate, and it cited them.
- **One of my own tests was flawed.** A pagination test had a timing bug that failed an app for using a perfectly reasonable 300 ms search delay. I kept the score as recorded and reported a corrected version next to it. It doesn't change the conclusion.

## What I'd do next

The obvious next experiment is a better sensor. A reviewer that runs an accessibility scanner, drives the UI like a user, and actually looks at every screenshot it takes. If the loop closes on the variables that actually fail, I'd expect a different result. Testing that is the only way to find out.

The broader lesson I'm taking into my own work: before adding a reviewer, a critic or a "verification step" to an agent pipeline, ask what it can measure that the system doesn't already control. If the answer is "nothing", you're paying for a second opinion that will always agree.

Everything is public: the spec, every agent's prompt, the protocol, the sealed tests and their hash, all six apps, the token counts from every session, and the full results. It's in the [Feedback Agent repository on GitHub](https://github.com/05Atharva/Feedback_Agent). If you run it with a different reviewer, a different model or a harder app, I'd really like to see what you get.
