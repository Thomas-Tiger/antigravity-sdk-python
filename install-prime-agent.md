# Install my-harness into Prime Agent

> **WARNING — SANDBOX REQUIRED.** This harness declares a deny-list that
> Prime Agent cannot enforce natively. Run it only inside an external
> sandbox (container / RVM per ADR-018). Denied capabilities:
> - `Read(./.env)`
> - `Read(./.env.*)`
> - `Bash(rm:*)`
> - `Bash(git push:*)`
> - `Write(*)`
> - `Edit(*)`
> See `SANDBOX-REQUIRED.md` for details.

Prime Agent loads tools from project skills and supports remote HTTP MCP integrations; local stdio MCP is not currently wired.

MCP (local): remote HTTP servers are emitted as Python-backed integrations; local stdio servers are listed as unsupported.

Sandbox: Prime Agent is not sandboxed. Denied capabilities require an external sandbox (ADR-247).
