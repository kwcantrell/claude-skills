# Security review

- Untrusted input reaching tools: the skill reads client code and error logs the user points at, with Read, Grep and Glob only; it runs nothing and calls no API, so injected text in those files can at most skew its advice. (Excessive agency, claim 5)
- Secrets: client code may hold or load API keys; the skill asks for none, and its advice is to log request ids, model names and usage, never keys. (Secret and credential exposure to agents, claim 3)
- Permissions: Read, Grep, Glob (read-only); no write-capable tool, no Bash, no power keys. (Grant agents least-privilege permissions, claim 1)
- Exfiltration paths: none; no network-capable tool is granted. (Indirect prompt injection through tool results and fetched content, claim 22)
- Dependencies: none (no scripts, hooks or MCP servers).
- Risk pages checked: indirect prompt injection (read-only, reviewed code treated as data), excessive agency and least privilege (minimal tools), secret exposure (no egress), MCP confused deputy and malicious MCP servers (no MCP server or token), delegation livelock and token cost growth (the skill advises capped retries and per-request refusal budgets, which bound retry loops in the reviewed code).
- Result: pass with notes — the recommended retries, refusal fallbacks and pacing change the cost and latency of the reviewed app; the instructions keep every retry capped and the Notes list the cost effects.
