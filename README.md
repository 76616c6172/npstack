# npstack

Curated, 1:1 AgentsInTheCloud (Nox fork) adaptation of [`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack) (v0.15.48) — 63 selected items across core contracts, 14 playbooks, 21 workflow skills, and all 24 engineering principles.

Invoke the main router with **`/npmode`** (or `/skill:npmode`). All 46 skills set `disable-model-invocation: true`, so zero skill tokens enter any agent's default context until explicitly invoked or read on demand.

## Delegation Model

- **Only Hub (`nox-hub`) delegates** — via `create_workspace`, `wait_for_workspaces`, `read_workspace`, and `park_workspace`.
- **Workspace agents (Pi, Built-in, Claude, Codex) execute directly** inside `/work` without spawning nested subagents.
- **Cross-workspace handoffs travel through pushed Git branches and exact commit SHAs** (or `/persistent`).

## Layout

```text
npstack/
├── manifest.json                 # Inventory of all 63 curated items
├── agents/
│   ├── np-agent.md               # Delegate worker wrapper
│   └── comment-sicko.md          # Read-only comment reviewer
└── skills/
    ├── npmode/
    │   ├── SKILL.md              # Router, non-negotiables, principles index, Hub-only delegation rules
    │   ├── worker.md             # First file read by spawned worker workspaces
    │   ├── playbooks/            # 14 engineering playbooks
    │   ├── references/           # bugbot-triage.md
    │   └── scripts/watch-pr/     # GitHub PR watcher used by babysit & shipping
    ├── <21 workflow skills>/SKILL.md
    └── <24 principle-* skills>/SKILL.md
```
