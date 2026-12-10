---
name: claude-api-error-handling
description: Reviews or writes error handling around Claude API calls - SDK retries and backoff, 429 rate limits and retry-after, spend-cap and ramp-limit 429s, 529 overloads, errors inside streams, and setting up a fallback model for refusals (stop_reason "refusal"). Use for "my Anthropic calls keep failing with 429 or 529", "add retries to this Claude client", "what should we do when Claude refuses", or a review of the try/except around Claude calls. Not for branching on stop_reason in a tool loop (handle-stop-reasons), truncated output (max_tokens), agent spend or token budgets, prompt-cache audits, or retrying non-Claude HTTP APIs.
allowed-tools: Read, Grep, Glob
---

## Instructions
- First find out whether the calls go through an official Anthropic SDK: it already retries twice by default (three attempts), and `max_retries` changes that count or turns retries off with 0. (Retry transient API errors with exponential backoff, claim 1)
- Remember what the SDK retries on its own: it follows an `x-should-retry` header when present, and otherwise retries connection errors, timeouts and statuses 408, 409, 429 and 5xx. (Retry transient API errors with exponential backoff, claim 2)
- Flag a hand-written retry loop wrapped around an SDK call: errors reach application code only after the SDK's retries are spent, so treat them as already retried and tune `max_retries` instead of retrying again immediately. (Retry transient API errors with exponential backoff, claim 5)
- For code that calls the API over raw HTTP without an SDK, honour `x-should-retry` and `retry-after` yourself, back off exponentially and stop after a fixed number of retries. (Retry transient API errors with exponential backoff, claim 3)
- Wait exactly as long as `retry-after` says when the response has it; otherwise back off exponentially, as the SDK does from 0.5 to 8 seconds. (Respect rate limits and the retry-after header, claim 1)
- Set the request timeout and `max_retries` together: the Python SDK times out after 10 minutes by default and retries timeouts twice, so a stuck call can take several timeout periods to fail. (Retry transient API errors with exponential backoff, claim 7)
- Branch on the error code in `error.details.error_code` first, then on the error type, then on the HTTP status, and handle a missing or unknown code by its type or status, since new codes can appear. (Handle API errors by type, HTTP status and error code, claim 1)
- Order the branches from narrow to broad: a spend-cap error arrives as a 429, so a generic 429 branch placed first would swallow it. (Handle API errors by type, HTTP status and error code, claim 2)
- Treat a 429 with the code `enforced_spend_limit_reached` as the monthly spend cap, not a rate limit: it has no `retry-after` and keeps failing until access resumes, so cap retries after any 429 and surface it instead of waiting. (Respect rate limits and the retry-after header, claim 2)
- On APIs other than the Messages API, such as Claude Managed Agents, the spend-cap 429 carries no code, so cap retries there too and never match on the error message text. (Handle API errors by type, HTTP status and error code, claim 4)
- Expect 429s below the published limits after a sharp rise in traffic (ramp limits). (Respect rate limits and the retry-after header, claim 3)
- After a `ramp_limit_exceeded` 429, hold traffic at the level where requests succeed and grow it by at most one step per minute; start bulk or scheduled jobs slowly and spread requests evenly. (Respect rate limits and the retry-after header, claim 6)
- Smooth out bursts as well: limits are a token bucket that may be enforced over intervals shorter than a minute, so a burst can get a 429 while the per-minute total is within the limit. (Respect rate limits and the retry-after header, claim 5)
- To pace before a 429 arrives, read the `anthropic-ratelimit-*` response headers (limit, remaining requests or tokens, reset time). (Respect rate limits and the retry-after header, claim 7)
- Where rate limits bind on input tokens, point out that prompt-cache reads do not count toward input-token or ramp limits, so a high cache hit rate raises throughput. (Respect rate limits and the retry-after header, claim 10)
- To avoid 429s from an Agent SDK app, dispatch large parallel subagent fan-outs in smaller batches: one wide fan-out can hit the API rate limits. (Respect rate limits and the retry-after header, claim 9)
- Handle HTTP 529 `overloaded_error` as temporary overload, separately from a 429 rate limit. (Overloaded errors during demand spikes, claim 1)
- Wrap the reading of a stream in its own error handling: an error event after the 200 (an overloaded_error among them) ends the stream with an error and is not retried by the SDK. (Retry transient API errors with exponential backoff, claim 4)
- In that stream handler, branch on the error's `error.type` (and `error_code`), not on the HTTP status or a code class, since the status there is 200 or missing. (Handle API errors by type, HTTP status and error code, claim 3)
- Add a separate catch for transport failures while streaming: a connection that drops mid-stream sends no error event and may escape the SDK's connection-error branch. (Retry transient API errors with exponential backoff, claim 6)
- When overload persists after retries, degrade gracefully, keeping partial functionality rather than failing the whole feature. (Overloaded errors during demand spikes, claim 5)
- Do not use the `fallbacks` parameter or the refusal-fallback middleware for overload, rate limits or server errors: they fire only on refusals and return those errors unchanged, so any switch to another model on overload is separate code you design yourself. (Fall back to another model on refusal, claim 4)
- Mention Priority Tier capacity against overload only for the models it covers (Opus 4.5 to 4.8, Sonnet 4.6, Haiku 4.5, Fable 5), as a legacy offer; requests beyond the commitment spill over to standard tier under `service_tier: "auto"`. (Overloaded errors during demand spikes, claim 4)
- Detect refusals in the success path: a safety-classifier refusal is an HTTP 200 with `stop_reason: "refusal"`, not an error, and the same request on another Claude model can usually be answered. (Fall back to another model on refusal, claim 2)
- Retry a refusal on a different model, never the same one, which usually refuses again. (Fall back to another model on refusal, claim 6)
- Do not retry a `reasoning_extraction` refusal on another model; change the prompt instead. (Fall back to another model on refusal, claim 13)
- Choose the mechanism by platform: server-side `fallbacks` for the simplest setup on the Claude API or Claude Models on Google Cloud (Anthropic managed), the SDK refusal-fallback middleware on any platform with an Anthropic SDK, and a manual retry with fallback credit for raw HTTP or custom logic. (Fall back to another model on refusal, claim 19)
- Server-side fallback takes `fallbacks: "default"` or up to three named models and returns one response naming the model that answered. (Fall back to another model on refusal, claim 3)
- The SDK middleware is configured once on the client with a fallback list and sends the fallback-credit header itself. (Fall back to another model on refusal, claim 16)
- For Claude Haiku 5.5 use the SDK middleware or a manual retry: it has neither server-side fallback nor fallback credit. (Fall back to another model on refusal, claim 15)
- On Bedrock's bedrock-mantle endpoint, implement fallback in the client; it does not support the `fallbacks` parameter. (Fall back to another model on refusal, claim 14)
- For Message Batches, collect the refused items from the results and resubmit them on a fallback model as a new batch or as direct requests. (Fall back to another model on refusal, claim 18)
- Check that fallback is set on every request path, including retry handlers, error-recovery branches and background workers. (Fall back to another model on refusal, claim 7)
- Set fallback on each request rather than through a shared flag or global config, and give model calls made inside tool execution (subagents) their own fallback. (Fall back to another model on refusal, claim 8)
- Budget refusal retries per request, not per turn or session. (Fall back to another model on refusal, claim 9)
- Keep later turns of a conversation on the fallback model once it has answered. (Fall back to another model on refusal, claim 10)
- Still handle the originally requested model being tried again on a later turn, since server-side sticky routing is best-effort. (Fall back to another model on refusal, claim 17)
- Discard partial output from a refusal that arrives mid-stream before falling back. (Fall back to another model on refusal, claim 11)
- Size the fallback model's rate limits for the expected refusal volume: if it is rate limited or overloaded, the API returns the original refusal and tries nothing further. (Fall back to another model on refusal, claim 5)
- Log the request id of every failed call (the `request-id` header, `request_id` in error bodies, `_request_id` on SDK objects) so it can be given to support. (Record token usage and request ids for every call, claim 1)
- Log a client-generated request id alongside it, since a timeout never yields a server id. (Record token usage and request ids for every call, claim 12)
- Log the model that actually served each call, which differs from the requested one when a fallback model answered. (Record token usage and request ids for every call, claim 9)

## Versions
- Claude API Messages API (rate limits, error codes and `anthropic-ratelimit-*` headers as documented Dec 2026); Claude Managed Agents for the uncoded spend-cap 429.
- Official Anthropic SDKs (retries, `max_retries`, `_request_id`); Anthropic Python SDK v2.x, API version 2026-10-21, for the 10-minute default timeout.
- Refusal fallback: Claude Fable 5.x, Opus 5, Opus 5.5, Sonnet 5.5 and Haiku 5.5 classifier refusals, server-side-fallback-2026-07-01 beta on the Claude API and Claude Models on Google Cloud (Anthropic managed), SDK middleware through client.beta.messages, Message Batches API, Amazon Bedrock bedrock-mantle.
- Priority Tier (legacy at 2026-12): Opus 4.5 to 4.8, Sonnet 4.6, Haiku 4.5, Fable 5; not the 5.x Opus, Sonnet or Haiku models.
- Claude Agent SDK for the subagent fan-out advice; graceful degradation applies to any model.

## Notes
- Latency: every SDK retry waits `retry-after` or 0.5 to 8 seconds of backoff, and timed-out requests are retried twice, so a failing call can take several timeout periods; tune `timeout` and `max_retries` together. (Respect rate limits and the retry-after header, claim 1) (Retry transient API errors with exponential backoff, claim 7)
- Cost: a spend-cap 429 keeps failing, so uncapped retries only burn time and requests. (Respect rate limits and the retry-after header, claim 2)
- Cost: Priority Tier is bought as a committed tokens-per-minute volume and is legacy at 2026-12. (Overloaded errors during demand spikes, claim 3) (Overloaded errors during demand spikes, claim 4)
- Latency: server-side fallback runs the retry inside the one API call, so a refused request takes longer to return. (Fall back to another model on refusal, claim 3)
- Cost: a refusal fallback can bill both the refused attempt and the retry; fallback credit refunds the fallback model's prompt-cache miss (not after a Haiku 5.5 refusal), budgets are per request, and staying on the fallback model avoids paying to re-cache. (Fall back to another model on refusal, claim 12) (Fall back to another model on refusal, claim 9) (Fall back to another model on refusal, claim 10) (Fall back to another model on refusal, claim 15)
- Gap: no approved source in the space covers jitter (randomized backoff) or a client-side switch to another model or region on overload, so the skill makes no claim about either and calls an overload switch the user's own design.
- Boundaries: this skill owns setting up and choosing a refusal fallback (server-side `fallbacks`, the SDK middleware, a manual retry on another model, and the fallback pitfalls); branching on `stop_reason` values inside a request loop (`end_turn`, `tool_use`, `max_tokens`, `pause_turn`, and detecting `"refusal"` there before routing it to the fallback) belongs to handle-stop-reasons; spend caps on agents belong to agent-budget-guardrails and cache-hit problems to prompt-cache-audit; this skill only notes that cache reads raise rate-limit headroom.
- Contested claims: none relied on.
