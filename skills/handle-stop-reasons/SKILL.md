---
name: handle-stop-reasons
description: Makes a Claude Messages API tool loop or response handler branch on every stop_reason (end_turn, tool_use, max_tokens, pause_turn, refusal, model_context_window_exceeded) and handle cut-off or off-schema output. Use for "handle every stop reason in my loop", "my loop exits on pause_turn", "Claude's JSON sometimes won't parse or is cut off", "what do I do when stop_reason is refusal". Not for HTTP errors, 429/529, retries or a model-fallback policy for refusals across requests (claude-api-error-handling), designing tools (design-agent-tools), turn or spend caps (agent-budget-guardrails), or general Claude API reference.
allowed-tools: Read, Grep, Glob
---

## Instructions
- Check stop_reason on every response before using its content: truncation and refusals arrive in successful HTTP 200 responses, so error handling never sees them. (Responses truncated at max_tokens, claim 6)
- Give each stop_reason (end_turn, tool_use, max_tokens, pause_turn, refusal, model_context_window_exceeded) its own branch that decides whether to use the response as-is, continue the conversation, retry or fall back, instead of treating everything that is not tool_use as finished. (Responses truncated at max_tokens, claim 6)
- Keep the conversation in the application: resend the full history on each request and append each assistant response's content unchanged, since thinking and tool_use blocks must go back as they came. (Keep conversation state in your application, claim 1)
- On tool_use, run the client tools and reply with only their tool_result blocks, the same tools and mcp_servers, and no text after the results, because a server or MCP tool call in the same response may still be waiting (anything else fails with 400). (Handle every stop_reason in agent loops, claim 2)
- Add new user input only once a response's stop_reason is neither tool_use nor pause_turn. (Handle every stop_reason in agent loops, claim 3)
- On pause_turn, resend the response content unchanged as an assistant message with the same tools and no new user message, and send the container id back so the turn's files are kept. (Handle every stop_reason in agent loops, claim 1)
- With async tools, do not end the loop at the first response that is not tool_use, since end_turn can arrive while a tool call is still running; the SDK tool runner does end there, so it does not support async tools. (Handle every stop_reason in agent loops, claim 4)
- On max_tokens or model_context_window_exceeded, treat the output as truncated: raise max_tokens or continue the response; only text a person just reads may be shown as-is, with a notice appended that it is incomplete. (Responses truncated at max_tokens, claim 7)
- When code parses the output or acts on it (tool calls, decisions, stored results), treat a max_tokens stop as a failure, not a result to act on, and set max_tokens generously: 64,000 for agentic work, 128,000 when a cut-off is costly, since a low cap does not make the model economize. (Responses truncated at max_tokens, claim 5)
- With thinking on, thinking and text share max_tokens, so a max_tokens stop can carry no text block at all: raise max_tokens and resend, or lower effort. (Responses truncated at max_tokens, claim 9)
- Expect model_context_window_exceeded only from Claude 4.5 models and newer, where input plus max_tokens may exceed the window; input alone over the window is a 400 error, not a stop reason. (Responses truncated at max_tokens, claim 3)
- When streaming, read stop_reason from the message_delta event: it is null in message_start. (Responses truncated at max_tokens, claim 8)
- Detect a refusal by branching on stop_reason (or stop_details.type), never on the response text or the inner stop_details fields, whose category and explanation can be null. (Handle every stop_reason in agent loops, claim 5)
- On a refusal, discard any partial output, including text already streamed, as incomplete. (Fall back to another model on refusal, claim 11)
- Route a refusal to a retry on a different Claude model, which can usually answer, never to the same model, which usually refuses again. (Fall back to another model on refusal, claim 6)
- For a reasoning_extraction refusal, change the prompt instead of switching models. (Fall back to another model on refusal, claim 13)
- Remove any schema field that asks for the model's step-by-step reasoning, which can cause that refusal, and ask for a short explanation instead. (Request structured outputs for machine-read responses, claim 11)
- To pick the fallback mechanism, use server-side fallback on the Claude API or Google Cloud, the SDK middleware on any platform with an Anthropic SDK, or a manual retry for raw HTTP. (Fall back to another model on refusal, claim 19)
- When code parses the output, use structured outputs rather than format instructions alone. (Request structured outputs for machine-read responses, claim 2)
- Even then, check stop_reason before parsing: a refusal or a max_tokens stop can return output that does not match the schema. (Request structured outputs for machine-read responses, claim 9)
- When structured output was cut off at max_tokens, retry with a higher max_tokens to get the complete object. (Responses truncated at max_tokens, claim 4)
- Find the answer's text block by its type, not its position (a thinking block can come first), then trim and validate it. (Request structured outputs for machine-read responses, claim 17)
- Compare enum and const values case-insensitively, since they can come back in a different case without an error. (Request structured outputs for machine-read responses, claim 10)
- Without structured outputs, validate the response text in code, since a system-prompt format instruction does not guarantee how the response starts. (Request structured outputs for machine-read responses, claim 16)

## Versions
- Claude Messages API, any model (stop_reason, streaming message_delta, stateless history); docs fetched 2026-12-10.
- Claude Messages API server tools (web search, code execution; pause_turn after the default 10 iterations), client and MCP tools, async tools.
- model_context_window_exceeded: Claude 4.5 models and newer (earlier models with beta header model-context-window-exceeded-2025-08-26).
- Classifier refusals: Claude Fable 5.x, Mythos 5.x, Opus 5 and 5.5, Sonnet 5.5, Haiku 5.5; server-side fallback beta server-side-fallback-2026-07-01; Anthropic SDK refusal-fallback middleware.
- Structured outputs (output_config.format, strict tool use) on all Claude models on the Messages API; prefill rejected from Claude 4.6 on.
- max_tokens guidance measured on Claude Opus 5.5 and Fable 5.2.

## Notes
- Cost: a response cut off at max_tokens is still billed and a retry at the same max_tokens usually fails again, so a generous max_tokens is cheaper than repeated cut-offs. (Responses truncated at max_tokens, claim 5)
- Cost: thinking and text share max_tokens, so a cap high enough for both allows longer, costlier responses. (Responses truncated at max_tokens, claim 9)
- Cost: falling back after a refusal can bill both attempts; fallback credit offsets the cache miss. (Fall back to another model on refusal, claim 12)
- Scope: setting up refusal fallback in depth (per request, every path, sticky routing, batches) lives on the Fall back to another model on refusal page (Fall back to another model on refusal, claim 19) and the claude-api-error-handling skill; this skill only routes the refusal branch.
- Contested claims: none relied on. The superseded prefill claim on Request structured outputs for machine-read responses (claim 19) is not used.
