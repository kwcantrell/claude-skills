---
name: bootstrap-agent-evals
description: Sets up or fixes a first eval suite for an LLM app or agent: measurable success criteria, tasks from real usage and edge cases, code graders then rubric LLM judges, repeated trials, runs on every prompt or model change. Use for "how do we start evaluating our agent", "is our eval set or test questions good enough", "a prompt tweak broke it and customers noticed", "eval scores jump between runs", "is a 1-10 LLM judge OK", "should evals assert tool calls". Not for prompt audits on a model switch (prompt-audit-on-model-change), agent design reviews (agent-design-reviewer), evals or trigger tests for Claude Code skills or plugins, or plain unit tests.
allowed-tools: Read, Grep, Glob
---

## Instructions
- Start with success criteria, before tasks or graders: if the team has no clear definition of success and no way to test against it, establish those first. (Define measurable success criteria before building, claim 1)
- Turn each vague goal into a specific, measurable target with a number and a trial count (under 0.1% of 10,000 outputs flagged, not "safe outputs"), and keep it achievable for current frontier models. (Define measurable success criteria before building, claim 3)
- Set several criteria measured together (task success, tone or safety, latency, cost) rather than one metric. (Define measurable success criteria before building, claim 4)
- Treat edge cases two engineers would grade differently as gaps in the spec to settle now; writing the tasks is how the team finds them. (Define measurable success criteria before building, claim 5)
- For capabilities the team plans but the agent cannot do yet, write capability evals now and iterate until they pass. (Define measurable success criteria before building, claim 6)
- Seed the task set with 20 to 50 simple tasks from real failures: the manual checks run before each release, the bug tracker and the support queue, ordered by user impact. (Build eval sets from real usage and edge cases, claim 4)
- If the app is new and has little usage, do not wait for a big suite: start with about 20 real queries, since early changes have effects large enough to show in a small sample. (Evaluate agents early with small samples, claim 1)
- Shape the set like the real task distribution and add the edge cases. (Build eval sets from real usage and edge cases, claim 2)
- Once there is traffic, mine production traces and the agent's historical sessions for new cases, and keep refining the data, since an ill-defined eval can score 100% and say nothing. (Build eval sets from real usage and edge cases, claim 7)
- Full-content traces copy prompts and responses as they are, so redact personal data before trace-derived cases are stored or shared. (Sensitive data leakage through prompts, outputs and logs, claim 1)
- Write each task so two domain experts would give the same pass or fail, and give it a reference solution that passes every grader, which proves the task is solvable and the graders work. (Build eval sets from real usage and edge cases, claim 5)
- Balance the set: for each behaviour, include cases where it should happen and cases where it should not, so the agent is not tuned to do it everywhere. (Build eval sets from real usage and edge cases, claim 6)
- On set size, start with the small curated set and grow toward many automatically graded cases once grading is automated and calibrated; say the sources differ here. (Build eval sets from real usage and edge cases, claim 3)
- Pick graders in this order: code checks (exact match, string match, state checks) wherever they work, LLM judges for judgment calls, and human grading sparingly to validate. (Grade with code first, then LLM judges with clear rubrics, claim 1)
- For an agent that changes state, check the end state in the environment (the record exists in the database), not what the agent says it did. (Evaluate agents early with small samples, claim 4)
- Grade the outcome by default; add a tool-call check only where the task must use a specific tool, kept loose (at least once, not exactly), and say the sources disagree. (Grade with code first, then LLM judges with clear rubrics, claim 5)
- Use an LLM judge for answer accuracy where string checks break on valid variations (a number in words, reports of varied structure). (Grade with code first, then LLM judges with clear rubrics, claim 9)
- Give every LLM judge a detailed rubric and a constrained output, such as correct or incorrect or a 1 to 5 scale. (Grade with code first, then LLM judges with clear rubrics, claim 2)
- For free-form output graded offline, one judge call per rubric that returns a 0.0 to 1.0 score and a pass or fail matched human judgement best. (Evaluate agents early with small samples, claim 2)
- Let the judge answer "Unknown" when it lacks information, and grade each rubric dimension with its own isolated judge. (Grade with code first, then LLM judges with clear rubrics, claim 7)
- Run the judge model with thinking on so it reasons before it scores. (Grade with code first, then LLM judges with clear rubrics, claim 3)
- Give multi-part tasks partial credit. (Grade with code first, then LLM judges with clear rubrics, claim 6)
- Combine a task's graders with one rule: a weighted threshold, all must pass, or a hybrid. (Grade with code first, then LLM judges with clear rubrics, claim 4)
- For a conversational agent, grade a verifiable end state plus rubrics for task completion and interaction quality, with a second LLM playing the user. (Grade with code first, then LLM judges with clear rubrics, claim 10)
- On Claude Managed Agents, write the judge's rubric as a Markdown document with per-criterion scoring for the session's outcome. (Grade with code first, then LLM judges with clear rubrics, claim 8)
- Test each LLM judge before relying on it: have human experts grade a sample and calibrate the judge until their verdicts barely diverge, then spot-check occasionally. (LLM-as-judge bias and grader errors, claim 2)
- Run several trials per task and report its success rate, since one pass or failure says little about a non-deterministic agent. (Run multiple trials per eval task, claim 1)
- Choose the metric from the product: pass@k when one success in k tries is enough, pass^k when every run must succeed (a 75% agent passes 3 of 3 only about 42% of the time). (Run multiple trials per eval task, claim 2)
- For coding agents, report pass@1. (Run multiple trials per eval task, claim 3)
- Run the eval agent like the production one, and start every trial from a clean environment so leftover state does not inflate or correlate results. (Benchmarks that do not reflect production, claim 3)
- When a task fails every trial, suspect the task or grader before the agent, and read the trials' full message and tool-call logs with their grades to tell real mistakes from graders rejecting valid answers. (LLM-as-judge bias and grader errors, claim 5)
- Read failures from the agent's side: did it have the tools and information the task needed? (Evaluate agents early with small samples, claim 5)
- Run the suite before launch and in CI/CD on every prompt, harness and model change. (Run evals on every prompt and model change, claim 2)
- Iterate prompts against development cases, then check against held-out evals before shipping. (Run evals on every prompt and model change, claim 1)
- Keep two suites: capability evals that start at a low pass rate, and regression evals near 100%; move capability tasks that pass reliably into the regression suite. (Run evals on every prompt and model change, claim 3)
- Record latency, tokens, cost per task and error rate on every run as baselines, which also make a later model upgrade a matter of days. (Run evals on every prompt and model change, claim 4)
- Name owners: one person or team owns the eval infrastructure, while domain experts and product engineers write most tasks and run the suite as routinely as unit tests. (Run evals on every prompt and model change, claim 7)
- Keep manual testing alongside the automated suite, since human testers catch failures evals miss. (Evaluate agents early with small samples, claim 3)
- For a new suite, answer with a plan: the success criteria with targets, the first tasks and where each comes from, the graders per task, trials and the metric, and when the suite runs; for a question about one part of an existing suite, answer that part with the instructions above that apply. Read the user's code or logs only when they point to them. (Define measurable success criteria before building, claim 2)

## Versions
- Any LLM application or agent; Claude docs on success criteria and evaluations (fetched 2026-12-10); Anthropic engineering post Demystifying evals for AI agents (2026); Anthropic Applied AI talk Prompting for Agents (2025)
- Claude 4 models in the Anthropic Research system (2025) for small-sample and single-judge findings; Claude agents including Opus 4.5 for grader-error and clean-environment findings
- Claude models that support thinking (judge with thinking on); Claude Agent SDK; Claude Managed Agents outcomes (beta, managed-agents-2026-04-01 header) and Managed Agents harness evals (Oct 2026)

## Notes
- Cost/latency: code graders are fastest and cheapest, LLM judges cost a model call each and human grading is slow and expensive, which is why the order is code first. (Grade with code first, then LLM judges with clear rubrics, claim 1)
- Cost/latency: a judge with thinking on spends more tokens and time per grade; isolated judges per dimension multiply judge calls. (Grade with code first, then LLM judges with clear rubrics, claim 3)
- Cost/latency: each extra trial repeats the task's full token and time cost, so trials times tasks times judges sets the bill for a run. (Run multiple trials per eval task, claim 1)
- Cost/latency: the suite doubles as the latency, token and cost baseline per task. (Run evals on every prompt and model change, claim 4)
- Contested, set size: Claude's eval docs favour many automatically graded questions over a few hand-graded ones, while the 2026 agent-evals post starts from 20 to 50 carefully specified tasks; the skill starts small and grows, as (Small curated eval set or large automated one) recommends. (Build eval sets from real usage and edge cases, claim 3)
- Contested, outcome or path: the 2026 agent-evals post grades the outcome, not the tool-call path; a 2025 Anthropic talk checks required tool calls in code. The skill grades the outcome and allows loose tool-call checks only where a tool is required, per (Grade the outcome or the tool-call path). (Grade with code first, then LLM judges with clear rubrics, claim 5)
- The trajectory-scoring preprint ((Grade with code first, then LLM judges with clear rubrics, claim 11), contested, GPT-4o agents) is not relied on.
- The single-judge and small-sample findings come from Anthropic's 2025 Research system on Claude 4 models; treat the 30% to 80% jump as an illustration of effect size, not a target.
