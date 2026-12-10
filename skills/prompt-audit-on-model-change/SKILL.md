---
name: prompt-audit-on-model-change
description: Audits Claude prompts, request parameters and response handling for a move to a new Claude model (over-followed instructions, prefill, budget_tokens, temperature), pins model IDs against retirement, and checks for regressions. Use for "we're upgrading to Opus 5.5, what breaks?", "since we changed the model string the bot is slower", a deprecation or retirement notice, pinning model IDs, moving production traffic to a new model gradually. Not for building evals from scratch (bootstrap-agent-evals), picking a model for a new app, stop reasons (handle-stop-reasons), errors or retries (claude-api-error-handling), tool design (design-agent-tools).
allowed-tools: Read, Grep, Glob
---

## Instructions
- Treat every model change as a prompt change: audit the system prompts, tool descriptions, skills and examples, not only the model string, since a newer model follows instructions written for an older one to the letter. (Audit prompts when you change models, claim 1)
- Before switching, read the target model's migration guide and the platform release notes. (Pin model versions and plan for deprecations, claim 8)
- Check the target's breaking changes against the code: moving to Claude Opus 5.5 affects requests that force tool use (tool_choice any or tool), turn thinking off, or use the computer_20251124 tool. (Pin model versions and plan for deprecations, claim 1)
- Remove legacy instructions such as "verify twice", "double-check everything" or "be maximally thorough": newer models obey them literally, adding tool rounds, output and cost with no accuracy gain. (Ask Claude to self-check its answer, claim 3)
- On Claude Opus 5, delete carried-over self-verification instructions rather than rewording them, because it already verifies its own work and over-verifies when told to. (Ask Claude to self-check its answer, claim 2)
- Soften emphatic wording written to fight undertriggering (CRITICAL, MUST, ALWAYS) into plain instructions, since newer models follow the system prompt more closely and overtrigger on it. (Write clear, direct instructions with context and examples, claim 5)
- Cut back guidance that pushed older models toward thoroughness or tool use, which overtriggers on the more proactive Claude 4.6 models and later. (Regressions after prompt or model changes, claim 2)
- Remove retired thinking settings and contradictory rules, and with thinking on any hand-rolled scratchpad: in Anthropic's migration evaluation removing them restored accuracy and the audit made the new model cheaper. (Audit prompts when you change models, claim 2)
- Find any prompt, schema field, tool input or example that asks the model to reproduce its reasoning in the output (a thinking or scratchpad section of the reply, a reasoning field, a running log of notes): that request is the reasoning_extraction risk on current models. (Keep reasoning in thinking blocks, not the output, claim 1)
- With thinking on, drop such requests, hand-rolled scratchpads included: ask for a short explanation or the evidence behind the result, and read the summarized thinking instead. (Keep reasoning in thinking blocks, not the output, claim 2)
- A reasoning_extraction refusal has no fallback model, so retrying does not help: the prompt has to change. (Keep reasoning in thinking blocks, not the output, claim 2)
- With thinking staying off, a manual chain-of-thought scratchpad in tags (think step by step, then the answer in answer tags) is allowed as the fallback, kept out of user-facing output by passing on only the answer; where the model declines to write its reasoning in tags, rely on thinking instead. (Keep reasoning in thinking blocks, not the output, claim 3)
- Remove assistant-turn prefill when moving to Claude 4.6 or later, where it returns a 400 error. (Regressions after prompt or model changes, claim 1)
- Replace a format-forcing prefill with structured outputs for schema JSON, or a system-prompt instruction for other formats, and validate the text in code. (Request structured outputs for machine-read responses, claim 16)
- Replace a manual thinking budget (budget_tokens) with adaptive thinking and the effort parameter on Claude 4.6 and later: it is deprecated on Opus 4.6 and Sonnet 4.6 and returns 400 from Claude 4.7 on. (Audit prompts when you change models, claim 3)
- Expect that switch to change behaviour, not only syntax: at lower effort Claude may skip thinking on easy inputs, so re-run evals after it. (Use adaptive thinking for complex multi-step reasoning, claim 6)
- Before sending a request with thinking turned off, check the Models API capability thinking.types.disabled, since models that do not support it answer with a 400 error. (Use adaptive thinking for complex multi-step reasoning, claim 1)
- Remove temperature, top_p and top_k from requests on API version 2026-10-21 (and on Claude 4.7 or later on earlier versions), where sending them returns a 400 error. (Model deprecation and retirement breaking production, claim 5)
- Move the deprecated beta output_format parameter to output_config.format with no beta header. (Request structured outputs for machine-read responses, claim 14)
- Read token limits and capabilities from the Models API instead of hardcoding them per model ID. (Query model capabilities with the Models API instead of hardcoding them, claim 1)
- In response handling, find the answer's text block by its type, not its position, because a thinking block can come first once thinking is on. (Request structured outputs for machine-read responses, claim 17)
- Make response and stream handling tolerate unknown enum values and event types, which Anthropic may add within an API version. (Pin model versions and plan for deprecations, claim 7)
- Pin the full model ID in production: an ID names one fixed model for its lifetime and updates ship under new IDs. (Pin model versions and plan for deprecations, claim 2)
- Replace a pre-4.6 convenience alias (such as claude-haiku-4-5) with its dated snapshot ID, because those aliases move to the newest snapshot. (Pin model versions and plan for deprecations, claim 3)
- Pin the SDK version too, and plan an SDK major upgrade when adopting a new API version, since each SDK major sends the API version current at its release. (Pin SDK versions and upgrade them deliberately, claim 1)
- List every model ID the app uses and track each one's deprecation and retirement schedule separately. (Model deprecation and retirement breaking production, claim 1)
- On Amazon Bedrock or Google Cloud, check that platform's own retirement dates rather than relying on Anthropic's email. (Model deprecation and retirement breaking production, claim 4)
- Find which models the API keys still call from the Claude Console Usage export, broken down by key and model, to locate deprecated-model usage. (Pin model versions and plan for deprecations, claim 5)
- Migrate before the retirement date, after testing the replacement on the app's own tasks, because a retired model's requests fail with 404 rather than degrading. (Model deprecation and retirement breaking production, claim 2)
- Check for regressions by running the app's eval suite on the old and new model before switching and again after the prompt edits. (Run evals on every prompt and model change, claim 2)
- Without evals, say so plainly: the team cannot tell a real regression from noise after the switch, so building a suite comes first. (Regressions after prompt or model changes, claim 3)
- Roll the change out in stages, and for long-running stateful agents keep the old and new versions running while traffic shifts gradually. (Version prompts and roll out model changes gradually, claim 3)
- Do not rely on canaries and spot checks alone, since they have missed intermittent degradation. (Version prompts and roll out model changes gradually, claim 1)
- In Claude Code, the bundled Claude API skill's prompt-audit command can scan the project and propose the edits as a diff for review. (Audit prompts when you change models, claim 4)
- Report findings as a reviewable list: each with its file and line, what was written for the old model, and the proposed edit. (Audit prompts when you change models, claim 4)

## Versions
- Claude Messages API, API versions 2023-06-01 and 2026-10-21 (temperature, top_p, top_k removed in 2026-10-21); docs fetched 2026-12-10.
- Migrations to Claude 4.6 and later, Claude 4.7 and later, Claude Opus 5, Sonnet 5, Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2 and Mythos 5.2; prefill accepted only on Claude 4.5 and earlier.
- Model IDs: pre-4.6 convenience aliases, 4.6 and later dateless pinned IDs; lifecycle on Anthropic-operated platforms, Amazon Bedrock and Google Cloud.
- Models API capabilities (thinking types, token limits), as of 2026-12.
- Anthropic Python SDK 2.0.0 and later (API version 2026-10-21); structured outputs output_config.format (Python SDK v1.0 and later rejects a dict output_format).
- Claude Code with the bundled Claude API skill (prompt-audit command).

## Notes
- Cost: legacy thoroughness and verification instructions add tool rounds and output that are billed with no accuracy gain; removing them is the main saving of the audit. (Audit prompts when you change models, claim 1) (Ask Claude to self-check its answer, claim 3)
- Cost: in Anthropic's 44-ticket migration evaluation the audited prompts made the new model both cheaper and more accurate. (Audit prompts when you change models, claim 2)
- Cost/latency: over-verification on Claude Opus 5 adds tokens and latency. (Ask Claude to self-check its answer, claim 2)
- Cost/latency: an existing eval suite turns a model upgrade into days of work and provides latency, token and cost-per-task baselines to compare the two models on. (Run evals on every prompt and model change, claim 4)
- Scope: building the eval suite is left to the bootstrap-agent-evals skill; this skill only says when to run it, on every model upgrade. (Run evals on every prompt and model change, claim 2)
- Scope: pinning an ID does not freeze serving behaviour entirely, so production monitoring still applies after the rollout. (Silent quality regressions in production, claim 1)
- Contested claims: none relied on. The superseded prefill claims (Write clear, direct instructions with context and examples claim 18; Request structured outputs for machine-read responses claim 19) and the superseded thinking-budget claim (Use adaptive thinking for complex multi-step reasoning claim 12) are not used.
