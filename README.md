# Pi_agent

Backup and snapshot of my global Pi coding agent configuration (`~/.pi/agent`).

## Contents

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Global agent instructions (layered every session). |
| `settings.json` | Pi settings, default model, installed packages, compaction overrides. |
| `mcp.json` | MCP server definitions (API keys redacted). |
| `models.json` | Custom local model provider (`qwen-local`, API key and host redacted). |
| `pi-auto-compact.json` | Auto-compaction thresholds. |
| `budget.json` | Session budget guard settings. |
| `trust.json` | Trusted local project paths. |
| `100x-config.json` | 100x Engineer role/model configuration. |
| `auth.example.json` | Shape of `auth.json`; real credentials are not stored here. |
| `backups/` | Timestamped backups of `AGENTS.md`, `settings.json`, and `mcp.json`. |

## Installed Pi packages

- `pi-env`
- `@pi-unipi/ralph`
- `@lnilluv/pi-ralph-loop`
- `pi-agent-orchestrator`
- `pi-budget-guard`
- `pi-auto-compact`
- `pi-reasonix`
- `@tintinweb/pi-tasks`
- `@appitlabs/blender-pipeline`
- `@nbafrank/pi-tks`
- `pi-lens`
- `pi-web-access`
- `git:github.com/addyosmani/agent-skills`
- `git:github.com/DietrichGebert/ponytail`

## MCP servers

`blender`, `mcp-server-brave-search`, `espidf`, `solidworks-mcp`, `pcb-router`, `kicad`, `kicad-pcb`, `open-websearch`, `context7`, `chrome-devtools`.

## Restore

1. Back up your existing `~/.pi/agent` directory.
2. Copy the desired files into `~/.pi/agent` (use `--no-clobber` or restore selectively).
3. Set real values for the placeholders:
   - `mcp.json`: `${BRAVE_API_KEY}`
   - `models.json`: `${QWEN_LOCAL_API_KEY}` and `http://YOUR_LOCAL_HOST:8095/v1`
   - `auth.json`: create from `auth.example.json` and add your real key
4. Install packages listed in `settings.json` or run `pi update --extensions`.
5. Restart Pi and verify with `pi mcp list` and `/reload`.

## Notes

- Secrets, `auth.json`, session logs, `models-store.json`, installed package trees, and binary cache files are intentionally excluded.
- `trust.json` and paths in backups reflect my local Windows machine; adjust before reuse.
- Backups may contain older instructions and intentionally preserved history.

## License

MIT — see `LICENSE`.
