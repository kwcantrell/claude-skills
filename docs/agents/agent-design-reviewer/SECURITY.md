# Security review

- Untrusted input reaching tools: the reviewed files can hold injected instructions; the agent is told to treat them as data, and with only read tools a successful injection can at worst skew the report, never write, run or send anything. (Excessive agency, claim 5)
- Secrets: the agent receives no credentials; Read could open a secret file in the repo, but nothing can carry it out except the report to the caller. (Secret and credential exposure to agents, claim 3)
- Permissions: Read, Grep, Glob only; no Write, Edit, Bash, WebFetch or MCP servers, and no power keys. (Grant agents least-privilege permissions, claim 1)
- Exfiltration paths: no network tool, no URL-taking read tool, no shell; the only output is the text report to the calling session. (Indirect prompt injection through tool results and fetched content, claim 22)
- Dependencies: none (no MCP servers, hooks or scripts).
- Malicious MCP servers and confused deputy (MCP OAuth) risks: not applicable, the agent connects to no MCP server and holds no token.
- Result: pass with notes — the report can still be steered by injected text in reviewed files, so a person should read findings before acting on them.
