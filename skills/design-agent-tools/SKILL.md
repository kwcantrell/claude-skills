---
name: design-agent-tools
description: Designs or revises the tools an LLM agent calls (MCP tools, Claude API tools, OpenAI-style function definitions, any framework) so it picks the right one, sends valid input and gets back only what it needs. Use for "design tools for my agent", "turn this API into MCP tools", designing the tools of a new MCP server, rewriting a tool or function description or schema, wrong tool choices, or responses that flood the agent's context. Not for installing or connecting existing MCP servers, an MCP server's transport or boilerplate on its own, writing code that calls an API directly, or writing Claude Code skill or agent descriptions.
allowed-tools: Read, Grep, Glob
---

## Instructions
- Start from the tasks the agent performs and shape tools around them, not one tool per existing API endpoint. (Design tools for agents, not for APIs, claim 1)
- Begin with a few tools for the high-impact workflows, each consolidating chained lookups (one get_customer_context instead of three lookups, search_contacts instead of list_contacts), and add more only when evaluation shows a need. (Design tools for agents, not for APIs, claim 2)
- Give every tool one clear purpose that no other tool overlaps; if a person could not say which tool fits a situation, merge or split them. (Design tools for agents, not for APIs, claim 3)
- Namespace related tools by service and resource (asana_search, asana_projects_search), and settle prefix versus suffix naming by evaluation. (Design tools for agents, not for APIs, claim 4)
- Keep each tool's arguments and results in formats a model writes and reads easily, close to ordinary text: no arguments that make the model count lines or offsets, and no code it must escape inside JSON strings. (Design tools for agents, not for APIs, claim 6)
- Make mistakes hard to make (poka-yoke), for example require absolute file paths instead of accepting relative ones. (Design tools for agents, not for APIs, claim 7)
- Write each description as a briefing for a new colleague: query formats, niche terms, how resources relate, at least one example call, edge cases and when to use a different tool. (Write precise tool descriptions and input schemas, claim 1)
- Treat the description as what makes Claude call the tool at all, so state plainly what it does and when to use it. (Write precise tool descriptions and input schemas, claim 5)
- Name parameters unambiguously (user_id, not user) and enforce inputs and outputs with strict schemas (types, enums, required fields). (Write precise tool descriptions and input schemas, claim 2)
- Where similarly named tools exist, spell out in each description how it differs, since wrong tool choice and wrong parameters are the most common failures. (Write precise tool descriptions and input schemas, claim 6)
- Add 1 to 5 realistic usage examples when conventions a JSON Schema cannot express matter (formats, id styles, which optional fields go together). (Write precise tool descriptions and input schemas, claim 7)
- For MCP servers, set tool annotations to disclose tools that reach the open world or make destructive changes. (Write precise tool descriptions and input schemas, claim 10)
- Return only high-signal fields (name, file_type) and drop low-level identifiers such as uuid, mime_type or raw image URLs. (Return concise, high-signal tool results, claim 1)
- Resolve opaque UUIDs to meaningful names or short 0-indexed ids before returning them. (Return concise, high-signal tool results, claim 2)
- Offer a response_format parameter ("concise" or "detailed") so the agent can choose how much it gets back. (Return concise, high-signal tool results, claim 3)
- Add pagination, range selection, filtering or truncation with sensible defaults to any tool whose results can grow large (Claude Code caps tool responses at 25,000 tokens by default). (Return concise, high-signal tool results, claim 4)
- Write errors and truncation notices as specific next steps for the agent (what to change, which parameter to narrow), never bare error codes or tracebacks. (Return concise, high-signal tool results, claim 5)
- With more than about 10 tools or 10K tokens of definitions, keep the three to five most-used tools loaded and defer the rest behind tool search. (Load tools on demand instead of up front, claim 6)
- Skip tool search for small, compact sets that are always used, since it adds a search step. (Load tools on demand instead of up front, claim 7)
- Include an evaluation plan for the tools: realistic multi-step tasks drawn from real use, each with a verifiable outcome, not toy single calls. (Evaluate tools on realistic multi-step agent tasks, claim 1)
- In that plan, track tool calls, tokens, runtime and tool errors as well as accuracy: invalid-parameter errors point to the description, redundant calls to pagination. (Evaluate tools on realistic multi-step agent tasks, claim 4)

## Versions
- Core design, description and result guidance (claims marked applies: any): any model and any agent framework, including OpenAI-style function calling.
- Claude API tool use (docs, 2026-12); Tool Use Examples (introduced in beta, late 2025); tool search server tool (beta late 2025, now a regular server tool).
- MCP servers with tool annotations; Claude Code's default tool-response cap.

## Notes
- Order of work: the instructions are listed in working order (tool set, then descriptions and schemas, then result size, loading, evaluation plan). No claim in the space prescribes an order of work or the shape of the answer, so no instruction states one; open question.
- Cost: usage examples in tool definitions cost extra input tokens. (Write precise tool descriptions and input schemas, claim 7)
- Cost: a response_format parameter cuts result tokens, from 206 to 72 in Anthropic's example. (Return concise, high-signal tool results, claim 3)
- Cost: pagination, filtering or truncation keep large results small. (Return concise, high-signal tool results, claim 4)
- Latency: tool search adds a search step before calls, so it pays off only with large tool sets. (Load tools on demand instead of up front, claim 7)
- Cost/latency: tool evaluations should track tokens and runtime as well as accuracy. (Evaluate tools on realistic multi-step agent tasks, claim 4)
- Contested claims: none relied on.
