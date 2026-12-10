# Security review

- Untrusted input reaching tools: the skill reads code, configs and prompts the user points at with Read, Grep and Glob only; it runs nothing and calls no service, so injected text in those files can at most skew advice. (Excessive agency, claim 1)
- Secrets: none handled; the skill never asks for API keys or billing credentials, and spend limits are set by the user in their console. (Secret and credential exposure to agents, claim 3)
- Permissions: Read, Grep, Glob (read-only); no write-capable tool, no Bash, no power keys. (Excessive agency, claim 5)
- Exfiltration paths: none; no network-capable tool is granted. (Indirect prompt injection through tool results and fetched content, claim 22)
- Dependencies: none.
- Result: pass with notes — the skill's own advice reduces a denial-of-wallet risk; it gives no protection against injected instructions in the reviewed agent beyond caps on what such an agent can spend.
