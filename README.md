# npstack

Curated, 1:1 AgentsInTheCloud (Nox fork) adaptation of [`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack) (v0.15.48) — 63 selected items across core contracts, 14 playbooks, 21 workflow skills, and all 24 engineering principles.

Invoke the main router with **`/npmode`** (or `/skill:npmode`). All 46 skills set `disable-model-invocation: true`, so zero skill tokens enter any agent's default context until explicitly invoked or read on demand.

## Layout

```text
npstack/
├── manifest.json                 # Inventory of all 63 curated items
├── agents/
│   ├── np-agent.md            # Delegate subagent wrapper
│   └── comment-sicko.md          # Read-only comment reviewer
└── skills/
    ├── npmode/
    │   ├── SKILL.md              # Router, non-negotiables, principles index, delegation rules
    │   ├── worker.md             # First file read by spawned delegates/workspaces
    │   ├── playbooks/            # 14 engineering playbooks
    │   ├── references/           # bugbot-triage.md
    │   └── scripts/watch-pr/     # GitHub PR watcher used by babysit & shipping
    ├── <21 workflow skills>/SKILL.md
    └── <24 principle-* skills>/SKILL.md
```

## How AgentsInTheCloud Installs It

AgentsInTheCloud polls this repository for new commits and notifies you in the sidebar and **Settings → Skills**. Updates are never applied automatically: click **Download update** to install atomically into `/home/agents-in-the-cloud/.npstack/live/` (read-only) and refresh symlinks for Hub, Built-in Agent, Pi CLI, Claude Code CLI, and Codex CLI.

Repository-local `AGENTS.md` and `.agents-in-the-cloud/skills/` always take precedence over global skills when names or rules conflict.
