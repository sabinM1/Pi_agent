# Pi_agent

Backup and snapshot of my global Pi coding agent configuration (`~/.pi/agent`).

## Contents

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Global agent instructions (layered every session). |
| `settings.json` | Pi settings, default model, subagent models, installed packages, compaction overrides. |
| `pi-shift-router.json` | Smart/Fast tier chains, judge, cache-aware routing, orchestration limits. |
| `mcp.json` | MCP server definitions (API keys redacted). |
| `models.json` | Custom providers (`surplus`, `qwen-local`; API keys and local host redacted). |
| `pi-auto-compact.json` | Auto-compaction thresholds. |
| `budget.json` | Session budget guard settings. |
| `trust.json` | Trusted local project paths. |
| `100x-config.json` | 100x Engineer role/model configuration. |
| `auth.example.json` | Shape of `auth.json`; real credentials are not stored here. |
| `backups/` | Timestamped backups of `AGENTS.md`, `settings.json`, and `mcp.json`. |

## Model routing

`pi-shift-router` owns every model choice. A cheap judge reads each turn and picks a tier, then
orchestration lets the Smart model plan, delegate implementation to Fast subagents, and review
what comes back.

| Tier | Model | Thinking | Used for |
| --- | --- | --- | --- |
| Smart | `surplus/gpt-6.3-astra` | `medium` | Planning, architecture, hard debugging, review judgement |
| Fast | `surplus/deepseek-v4.1-flash-1017` | `high` | Implementation, tests, recon, routine edits, all subagents |

- Judge mode `fast-chain` (the judge runs on the Fast chain — same provider, shared cache).
- Cache-aware routing on: it penalises switches that would cold-start a prompt cache, and keeps a
  tier for several turns before downgrading instead of flipping every message.
- Orchestration `auto`: complex turns go Smart CTO → Fast workers, capped at 6 rounds with an
  escalation after 2 failed worker attempts per phase.
- Smart tier lists the Fast model as its priority-2 fallback, so a funded-out or rate-limited
  Smart model degrades in place instead of failing the turn.

## Installed Pi packages

- `pi-env`
- `@pi-unipi/ralph`
- `@lnilluv/pi-ralph-loop`
- `pi-shift-router`
- `pi-subagents`
- `pi-budget-guard`
- `pi-auto-compact`
- `pi-reasonix`
- `@tintinweb/pi-tasks`
- `@appitlabs/blender-pipeline`
- `@nbafrank/pi-tks`
- `pi-lens`
- `pi-web-access`
- `pi-agent-notify`
- `git:github.com/addyosmani/agent-skills`
- `git:github.com/DietrichGebert/ponytail`

`pi-agent-orchestrator` is no longer installed: it and `pi-subagents` both register a `subagent`
tool, which Pi rejects as a conflict. `pi-subagents` won because shift-router's orchestration is
written against its tool shape.

## MCP servers

`blender`, `mcp-server-brave-search`, `espidf`, `solidworks-mcp`, `pcb-router`, `kicad`, `kicad-pcb`, `open-websearch`, `context7`, `chrome-devtools`.

## Restore

1. Back up your existing `~/.pi/agent` directory.
2. Copy the desired files into `~/.pi/agent` (use `--no-clobber` or restore selectively).
3. Set real values for the placeholders:
   - `mcp.json`: `${BRAVE_API_KEY}`
   - `models.json`: `${SURPLUS_API_KEY}`, `${QWEN_LOCAL_API_KEY}`, and `http://YOUR_LOCAL_HOST:8095/v1`
   - `auth.json`: create from `auth.example.json` and add your real key
4. Install packages listed in `settings.json` or run `pi update --extensions`.
5. Restart Pi and verify with `pi mcp list`, `/router status`, and `/reload`.

## Notes

- Secrets, `auth.json`, session logs, `models-store.json`, installed package trees, and binary cache files are intentionally excluded.
- `trust.json` and paths in backups reflect my local Windows machine; adjust before reuse.
- Model IDs in `settings.json`, `pi-shift-router.json`, and `AGENTS.md` are provider-specific. Swap them for models you can authenticate before restoring.
- Backups may contain older instructions and intentionally preserved history.

## License

MIT — see `LICENSE`.
