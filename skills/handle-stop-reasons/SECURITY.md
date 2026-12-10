# Security review

- Untrusted input reaching tools: the skill reads the user's handler or loop code with Read, Grep and Glob only and runs nothing, so injected text in those files can at most skew advice, never act. (Excessive agency, claim 5)
- Secrets: none handled; the skill asks for no API keys and its advice keeps keys in the application. (Secret and credential exposure to agents, claim 3)
- Permissions: Read, Grep, Glob (read-only); no write-capable tool, no Bash, no power keys. (Grant agents least-privilege permissions, claim 1)
- Exfiltration paths: none; no network-capable or URL-taking tool is granted. (Indirect prompt injection through tool results and fetched content, claim 22)
- Dependencies: none (no scripts, hooks or MCP servers).
- Risk pages checked: Excessive agency, Indirect prompt injection, Secret and credential exposure, Jailbreaks and direct prompt injection, Confused deputy and Malicious MCP servers (no MCP or OAuth in the skill), Runaway token spend, Unbounded consumption and Token cost growth (the advice raises max_tokens, which bills only tokens generated; turn caps are left to agent-budget-guardrails), Responses truncated at max_tokens (the topic).
- Result: pass with notes — raising max_tokens and retrying on another model both add spend per request; loops built from this advice still need turn and spend caps from the budget-guardrails practice.
