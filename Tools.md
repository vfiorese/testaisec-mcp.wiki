# Tools — Free MCP & Website Security Tools

All free, no signup to start, at [testaisec.com](https://testaisec.com).

## MCP Security Checker

Paste your MCP server URL. We run the standard `initialize` and `tools/list` calls any client makes and report:

- Authentication (open vs. protected endpoint)
- Every exposed tool, classified read / write / destructive
- Sensitive parameter names (tokens, passwords, keys)
- CORS, security headers, and TLS

We never call any of your tools.

## Website Security Checker

Headers, TLS, exposed files, and public well-known metadata — with the fix for each finding in plain language.

## MCP Server (for AI assistants)

This repository is TestAIsec's own MCP server. Point your AI assistant at it and it can run a check for you:

`https://testaisec.com/mcp`

Tools: `scan_mcp_server`, `scan_website`, `check_headers`, `check_tls`, `check_exposed_files`, `check_mcp_wellknown`, `check_security_txt`, `get_score`.

## Honest scoring

Anything we cannot verify is marked **not verified** and stays out of the score. A blocked check is never counted as a pass. No certificate, no promise of protection.
