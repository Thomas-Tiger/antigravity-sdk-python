# SANDBOX REQUIRED

> **WARNING: Prime Agent cannot enforce this harness's deny-list.**

Prime Agent executes model-written Python at user permission level with
no native allow/deny enforcement — its own security notes state that
worker/kernel processes are not sandboxes. This harness declares the
following denied capabilities, which **must** be enforced by an external
sandbox (container, RVM per ADR-018, or equivalent) before running
Prime Agent against untrusted input:

- `Read(./.env)`
- `Read(./.env.*)`
- `Bash(rm:*)`
- `Bash(git push:*)`
- `Write(*)`
- `Edit(*)`

Do not run this harness on Prime Agent outside such a sandbox.
