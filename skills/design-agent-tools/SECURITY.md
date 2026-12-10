# Security review

- Untrusted input reaching tools: the skill reads tool definitions and code the user points at with Read, Grep and Glob only; it runs nothing and calls no external service, so injected text in those files can at most skew advice, never act. (Excessive agency, claim 1)
- Secrets: none handled; the skill never asks for or stores credentials. (Secret and credential exposure to agents, claim 3)
- Permissions: Read, Grep, Glob (read-only); no write-capable tool, no Bash, no power keys. (Excessive agency, claim 5)
- Exfiltration paths: none; no network-capable tool is granted. (Indirect prompt injection through tool results and fetched content, claim 22)
- Dependencies: none.
- Result: pass with notes — the guidance covers tool ergonomics only; tools that read untrusted content or take destructive actions also need the space's injection and confirmation practices, which this skill points to only through MCP tool annotations.
