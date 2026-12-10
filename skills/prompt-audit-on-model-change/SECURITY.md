# Security review

- Untrusted input reaching tools: the skill reads the user's prompts and request code with Read, Grep and Glob only and runs nothing, so injected text in those files can at most skew the advice, never act. (Excessive agency, claim 5)
- Secrets: none handled; the audit reads request code, which may contain keys, and the skill neither asks for nor repeats them. (Secret and credential exposure to agents, claim 3)
- Permissions: Read, Grep, Glob (read-only); no write-capable tool, no Bash, no power keys; edits are proposed for the user to apply. (Grant agents least-privilege permissions, claim 1)
- Exfiltration paths: none; no network-capable or URL-taking tool is granted. (Indirect prompt injection through tool results and fetched content, claim 22)
- Dependencies: none (no scripts, hooks or MCP servers). The Claude API skill's prompt-audit command is only mentioned, not invoked.
- Risk pages checked: Excessive agency, Indirect prompt injection, Jailbreaks and direct prompt injection, Secret and credential exposure, Sensitive data leakage, Confused deputy and Malicious MCP servers (no MCP or OAuth), Runaway token spend, Unbounded consumption, Token cost growth (the advice removes over-verification and so lowers spend), Regressions after prompt or model changes and Model deprecation and retirement breaking production (the topic), Silent quality regressions in production.
- Result: pass with notes — running evals on two models before and after a change costs tokens; that spend is the eval suite's, governed by its own budget.
