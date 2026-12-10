---
name: agent-budget-guardrails
description: Reviews or adds limits that stop an LLM agent or multi-agent system running up unbounded token cost: exit conditions, turn caps, subagent depth and concurrency, session and spend budgets, per-user quotas and spend tracking. Use for "cap my agent's spend", "it looped all night and burned $900", "add maxTurns or maxBudgetUsd", "limit how many subagents it spawns", "could a user run up our API bill", "is our spend cap enough", "a verifier or retry loop that never stops". Not for prompt caching (prompt-cache-audit), agent design reviews (agent-design-reviewer), 429 retries (claude-api-error-handling) or cloud billing alerts unrelated to agents.
allowed-tools: Read, Grep, Glob
---

## Instructions
- List every loop in the system (the main agent, each subagent, each workflow run) and check that each has an exit condition: a final-output tool call, a structured output, an error or a maximum number of turns. (Cap agent turns, depth and spend in the harness, claim 1)
- Enforce limits in the harness, not only in the prompt: prompt instructions only steer how much a model delegates, and Claude Opus 5 delegates more readily than earlier models. (Cap agent turns, depth and spend in the harness, claim 4)
- Set maxTurns (max_turns in Python) on every Agent SDK session and on each subagent, since neither has a timeout or wall-clock deadline of its own. (Cap agent turns, depth and spend in the harness, claim 2)
- Cap subagent nesting depth, the number of concurrent subagents and total spend (maxBudgetUsd), because subagents can spawn subagents and spend has no limit by default. (Cap agent turns, depth and spend in the harness, claim 3)
- Check the product's own ceiling before picking a depth: Agent SDK subagents may nest up to 3 layers below the main agent, Managed Agents allows one level of delegation. (Orchestrator-worker multi-agent pattern, claim 19)
- On Claude Managed Agents, set the session budget when the session is created, since it cannot be added to an existing session; workflow runs count against it and pause at it. (Cap agent turns, depth and spend in the harness, claim 5)
- Do not use max_tokens as a spend cap; cap money with platform controls, and handle the session pausing with stop_reason budget_reached. (Cap agent turns, depth and spend in the harness, claim 6)
- Keep an organization or workspace spend limit below the tier cap as the final backstop, and treat its HTTP 400 invalid_request_error as budget exhausted, not as a 429 to retry. (Cap agent turns, depth and spend in the harness, claim 7)
- Bound tool-driven cost: web search bills per search and its results return as input on every later turn, so cap web fetch content with max_content_tokens. (Runaway token spend from agent loops, claim 1)
- Count code execution container time (5-minute minimum, billed even when files are attached and the tool is never called) in the budget. (Runaway token spend from agent loops, claim 2)
- Count Managed Agents session runtime, billed per running session-hour on top of tokens, in the budget. (Runaway token spend from agent loops, claim 5)
- Expect the bill to track re-sent context times request count, not output length, so a turn cap is also a context-cost cap. (Runaway token spend from agent loops, claim 6)
- Size each cap from the tail of real runs, not the median: a few hard tasks carry much of the cost, and failed tasks bill their tokens plus the retry. (Runaway token spend from agent loops, claim 3)
- Find open-ended effort instructions in the prompts ("keep searching until you find the best source") and add that stopping after a few tool calls is acceptable. (Runaway token spend from agent loops, claim 4)
- Give a lead agent explicit effort-scaling rules, from one agent with a few tool calls for a simple fact up to many subagents only for complex research. (Orchestrator-worker multi-agent pattern, claim 7)
- Say in the prompt when subagents are not warranted, since recent models spawn them even where a direct call is faster. (Use multi-agent systems only for parallelizable, breadth-first tasks, claim 3)
- Flag a multi-agent setup whose task is not valuable enough for its token bill, and point to (How to split work across agents) rather than redesigning the structure here. (Token cost growth in multi-agent systems, claim 3)
- Use the multiplier when estimating: agents use about 4× the tokens of chat and multi-agent systems about 15×. (Token cost growth in multi-agent systems, claim 2)
- Count or cap advisor consultations in long sessions, since each one resends the whole conversation at the advisor model's rates. (Token cost growth in multi-agent systems, claim 8)
- Pair every budget cap with a progress check that aborts a loop making no progress, because a cap only turns a stuck verification loop into earlier budget exhaustion. (Delegation-induced livelock in verification loops, claim 6)
- Wherever users or the public can start the agent, treat request volume itself as an attack on a pay-per-use bill, needing no exploit. (Unbounded consumption by users or attackers, claim 2)
- Bound consumption per user at the application edge: validate input size, rate-limit, set per-user quotas, and cap queued and total actions. (Unbounded consumption by users or attackers, claim 3)
- Add timeouts and throttling to expensive operations, and log resource use so unusual consumption is caught early. (Unbounded consumption by users or attackers, claim 4)
- Alert on spend from per-request usage, not from organization usage reports, which lag about 30 minutes (cost reports are daily). (Record token usage and request ids for every call, claim 20)
- Tag usage with the subagent, skill or plugin that caused it, so a runaway branch can be found below the session level. (Record token usage and request ids for every call, claim 14)
- Sum over usage.iterations when the advisor tool, compaction or a fallback model is enabled, or the tracked spend runs low. (Record token usage and request ids for every call, claim 24)
- On Managed Agents, read usage from the session.usage event, which also fires when a thread pauses at its budget. (Record token usage and request ids for every call, claim 16)

## Versions
- Claude Agent SDK (TypeScript and Python) with Claude Code, Dec 2026: maxTurns, maxBudgetUsd, subagent depth and concurrency limits.
- Claude Managed Agents (beta), multiagent_20261001 and dynamic workflows, Dec 2026: session budgets, session.usage, advisor setting.
- Claude API Messages API, 2026-12: workspace spend limits, web search, web fetch and code execution tools, usage.iterations.
- Claude Opus 5 and later for delegation behaviour; Claude 4 models for the 4× and 15× token figures.
- Any LLM application for the OWASP Top 10 for LLM Applications 2025 (LLM10) controls.

## Notes
- Cost: turn caps, depth, concurrency and spend limits are the controls this skill exists for. (Cap agent turns, depth and spend in the harness, claim 2) (Cap agent turns, depth and spend in the harness, claim 3) (Cap agent turns, depth and spend in the harness, claim 4) (Cap agent turns, depth and spend in the harness, claim 5) (Cap agent turns, depth and spend in the harness, claim 6) (Cap agent turns, depth and spend in the harness, claim 7)
- Cost: web search ($10 per 1,000 searches plus results as input), web fetch content, code execution container time and Managed Agents runtime ($0.08 per session-hour) all bill outside the model's output tokens. (Runaway token spend from agent loops, claim 1) (Runaway token spend from agent loops, claim 2) (Runaway token spend from agent loops, claim 5)
- Cost: two of 20 problems carried 43% of one run's cost, so caps sized on the median cut off legitimate hard tasks or let failures through. (Runaway token spend from agent loops, claim 3)
- Cost: open-ended search instructions filled the context window when no ideal source existed. (Runaway token spend from agent loops, claim 4)
- Cost: the over-96%-input finding comes from a community preprint on open-weight models with OpenCode and pi, not Claude; treat it as direction, not a Claude figure. (Runaway token spend from agent loops, claim 6)
- Cost: agents use about 4× and multi-agent systems about 15× the tokens of chat; multi-agent setups pay only for valuable tasks; advisor consultations get dearer late in a session. (Token cost growth in multi-agent systems, claim 2) (Token cost growth in multi-agent systems, claim 3) (Token cost growth in multi-agent systems, claim 8)
- Cost: effort-scaling rules and guidance against needless subagents cut spend; subagent overuse also adds latency. (Orchestrator-worker multi-agent pattern, claim 7) (Use multi-agent systems only for parallelizable, breadth-first tasks, claim 3)
- Cost/latency: OWASP frames unbounded consumption as economic loss and degraded service; timeouts and throttling trade some latency for bounded cost. (Unbounded consumption by users or attackers, claim 1) (Unbounded consumption by users or attackers, claim 2) (Unbounded consumption by users or attackers, claim 3) (Unbounded consumption by users or attackers, claim 4)
- Cost: usage tracking is how caps are checked; reports lag, tags attribute spend, and usage.iterations and session.usage hold tokens the top-level totals miss. (Record token usage and request ids for every call, claim 14) (Record token usage and request ids for every call, claim 16) (Record token usage and request ids for every call, claim 20) (Record token usage and request ids for every call, claim 24)
- Cost: the livelock finding (a tighter cap only brought budget exhaustion sooner) was measured on small open-weight models, not Claude; the advice to add a progress check is kept because a cap alone bounding cost but not progress holds for any loop. (Delegation-induced livelock in verification loops, claim 6)
- Not covered: no claim prescribes concrete cap values or a report format, so the skill names which limits to add and leaves numbers to the user's own tail measurements.
- Contested claims: none relied on. The decision on whether to split work across agents lives in (How to split work across agents) and is linked, not repeated.
