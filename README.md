# agent-design-kit

Skills and agents from the Building distributed applications with Claude research wiki, each instruction traced to a cited claim (SOURCES.md).

## Skills

- **agent-budget-guardrails**: Reviews or adds limits that stop an LLM agent or multi-agent system running up unbounded token cost: exit conditions, turn caps, subagent depth and concurrency, session and spend budgets, per-user quotas and spend tracking. Use for "cap my agent's spend", "it looped all night and burned $900", "add maxTurns or maxBudgetUsd", "limit how many subagents it spawns", "could a user run up our API bill", "is our spend cap enough", "a verifier or retry loop that never stops". Not for prompt caching (prompt-cache-audit), agent design reviews (agent-design-reviewer), 429 retries (claude-api-error-handling) or cloud billing alerts unrelated to agents.
- **bootstrap-agent-evals**: Sets up or fixes a first eval suite for an LLM app or agent: measurable success criteria, tasks from real usage and edge cases, code graders then rubric LLM judges, repeated trials, runs on every prompt or model change. Use for "how do we start evaluating our agent", "is our eval set or test questions good enough", "a prompt tweak broke it and customers noticed", "eval scores jump between runs", "is a 1-10 LLM judge OK", "should evals assert tool calls". Not for prompt audits on a model switch (prompt-audit-on-model-change), agent design reviews (agent-design-reviewer), evals or trigger tests for Claude Code skills or plugins, or plain unit tests.
- **claude-api-error-handling**: Reviews or writes error handling around Claude API calls - SDK retries and backoff, 429 rate limits and retry-after, spend-cap and ramp-limit 429s, 529 overloads, errors inside streams, and setting up a fallback model for refusals (stop_reason "refusal"). Use for "my Anthropic calls keep failing with 429 or 529", "add retries to this Claude client", "what should we do when Claude refuses", or a review of the try/except around Claude calls. Not for branching on stop_reason in a tool loop (handle-stop-reasons), truncated output (max_tokens), agent spend or token budgets, prompt-cache audits, or retrying non-Claude HTTP APIs.
- **design-agent-tools**: Designs or revises the tools an LLM agent calls (MCP tools, Claude API tools, OpenAI-style function definitions, any framework) so it picks the right one, sends valid input and gets back only what it needs. Use for "design tools for my agent", "turn this API into MCP tools", designing the tools of a new MCP server, rewriting a tool or function description or schema, wrong tool choices, or responses that flood the agent's context. Not for installing or connecting existing MCP servers, an MCP server's transport or boilerplate on its own, writing code that calls an API directly, or writing Claude Code skill or agent descriptions.
- **handle-stop-reasons**: Makes a Claude Messages API tool loop or response handler branch on every stop_reason (end_turn, tool_use, max_tokens, pause_turn, refusal, model_context_window_exceeded) and handle cut-off or off-schema output. Use for "handle every stop reason in my loop", "my loop exits on pause_turn", "Claude's JSON sometimes won't parse or is cut off", "what do I do when stop_reason is refusal". Not for HTTP errors, 429/529, retries or a model-fallback policy for refusals across requests (claude-api-error-handling), designing tools (design-agent-tools), turn or spend caps (agent-budget-guardrails), or general Claude API reference.
- **harden-agent-against-prompt-injection**: Reviews an agent or tool-using app that reads untrusted third-party content (tool results, web pages, emails, retrieved documents, MCP tool output) for indirect prompt injection and recommends layered fixes, damage-limiting controls first. Use for "review my agent for indirect prompt injection", "harden my tool-use loop so a fetched page or email can't make it send mail, delete files or run commands", or a RAG app or browser agent that could be hijacked by what it reads. Not for direct jailbreaks typed by users, SQL, command or other code injection, or MCP server authorization (OAuth, tokens, confused deputy).
- **prompt-audit-on-model-change**: Audits Claude prompts, request parameters and response handling for a move to a new Claude model (over-followed instructions, prefill, budget_tokens, temperature), pins model IDs against retirement, and checks for regressions. Use for "we're upgrading to Opus 5.5, what breaks?", "since we changed the model string the bot is slower", a deprecation or retirement notice, pinning model IDs, moving production traffic to a new model gradually. Not for building evals from scratch (bootstrap-agent-evals), picking a model for a new app, stop reasons (handle-stop-reasons), errors or retries (claude-api-error-handling), tool design (design-agent-tools).
- **prompt-cache-audit**: Audits Claude API requests for prompt-caching wins and misses (prefix stability, breakpoints, TTL, minimum length) and recommends fixes. Use for "add prompt caching to my Claude calls", "why is cache_read_input_tokens always 0", "cache tokens stay 0 with no error", "cache_creation_input_tokens high on every turn", a cache that expires when users go idle, an agent's input bill growing every turn, or code resending the same long prompt. Not for spend caps or loop limits (agent-budget-guardrails), 429s and retries (claude-api-error-handling), rewording prompts for a new model (prompt-audit-on-model-change), or HTTP, CDN or Redis response caching.

## Agents

- **agent-design-reviewer**: Reviews an LLM agent's design or code and returns ranked findings citing research-wiki claims. Read-only. Use proactively, rather than answering yourself, when the user wants an agent design reviewed or critiqued, pasted or in repo files ("any thoughts on our agent's prompt and tools?", "should this be multi-agent"), including agents built from Claude Code skills and subagents when the question is the pipeline's design (orchestration, subagent count, verification). Not for building agents, explaining concepts, debugging, editing or reviewing the wording of one skill or subagent file (description, frontmatter, tools list), or code with no model-driven steps (one LLM call, retrieve-then-answer RAG), unless the user asks for this agent by name.

## Install

In Claude Code, add the repository's marketplace and install the plugin:

```
/plugin marketplace add kwcantrell/claude-skills
/plugin install agent-design-kit@claude-skills
```

Or load this release from a clone of its tag:

```
git clone --branch v0.2.2 --depth 1 https://github.com/kwcantrell/claude-skills.git agent-design-kit
claude --plugin-dir ./agent-design-kit
```

## How it was built

This plugin was exported from a Study research wiki. Every instruction in a skill or agent traces to a cited claim in that wiki. Each skill and agent passed the evals, trigger, security and validation gates, and a person approved it before it shipped.

SOURCES.md lists every cited claim with the documents behind it. Each skill’s EVALS.md and SECURITY.md (`docs/agents/<name>/` for an agent) hold its evals and security review.

## License

MIT. See LICENSE.
