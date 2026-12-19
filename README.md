# my-harness

> Maintain an existing repo: triage what changed, benchmark, release-check, security-flag

Generated with the [metaharness](https://github.com/ruvnet/metaharness) web UI.

- **Template:** Repo Maintainer
- **Hosts:** Claude Code, OpenClaw, OpenAI Codex, GitHub Copilot, Hermes Agent, pi.dev, Prime Agent
- **Memory:** agentdb · **Routing:** 3-tier · **Mode:** powered-by

## Quick start

```bash
npm install
npm test
node bin/cli.js doctor
```

## Agents

| Agent | Role |
|---|---|
| `maintainer` | Triages the repo state — what changed, what is risky, what to review first. |
| `benchmarker` | Runs the perf gates and reports regressions. |
| `release` | Drafts the GitHub release body + runs the readiness gates. |
| `security` | Flags risky MCP grants, leaked secrets, dangerous diffs. |

## Publish

```bash
npm publish            # ship to npm under your own name
npx my-harness init   # your users bootstrap the harness
```

Built on [@metaharness/kernel](https://www.npmjs.com/package/@metaharness/kernel) — a Rust → WASM + NAPI-RS kernel that runs identically on every platform.
