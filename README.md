# archflow-claude-skill

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that teaches Claude how to navigate and contribute to [ArchFlow](https://github.com/TheAlexPG/ArchFlow), the C4-style architecture-modeling tool.

## What is this?

`SKILL.md` is a reference document that Claude Code (and other agents that support the [agentskills.io](https://agentskills.io) format) loads on demand when you're working in the ArchFlow codebase. It captures the project-specific conventions that aren't obvious from any single file:

- Layered backend architecture (router → service → SQLAlchemy)
- Realtime fanout pattern (workspace channel + per-diagram channel)
- Frontend server-state vs UI-state separation (TanStack Query vs Zustand)
- Auth model (JWT and `ak_` API keys, the unenforced `permissions` field, workspace RBAC)
- Alembic migration discipline (always-reversible)
- The PR-based git workflow (branch naming, conventional commits, squash merge)
- Common pitfalls (workspace header, fanout-before-delete, hand-editing the generated client)

## Installation

The skill is a single file. Drop it where Claude Code looks for skills.

### Per-user (works in every project)

```bash
mkdir -p ~/.claude/skills/archflow-developer
curl -fsSL https://raw.githubusercontent.com/TheAlexPG/archflow-claude-skill/main/SKILL.md \
  -o ~/.claude/skills/archflow-developer/SKILL.md
```

### Per-project (committed alongside ArchFlow)

```bash
mkdir -p .claude/skills/archflow-developer
curl -fsSL https://raw.githubusercontent.com/TheAlexPG/archflow-claude-skill/main/SKILL.md \
  -o .claude/skills/archflow-developer/SKILL.md
```

Either path works. Per-user installs apply to every Claude Code session you start; per-project installs follow the repo around so collaborators pick them up automatically.

### Via git submodule (if you want updates)

```bash
git submodule add https://github.com/TheAlexPG/archflow-claude-skill.git .claude/skills/archflow-developer
git submodule update --remote .claude/skills/archflow-developer
```

## Verifying it loaded

Start Claude Code in your ArchFlow checkout and ask something project-specific, e.g. "How do I add a new endpoint?" or "Where does the WebSocket fanout live?". Claude should pull from the skill instead of doing a generic FastAPI explanation.

If it doesn't, double-check that:

1. The file is at `~/.claude/skills/archflow-developer/SKILL.md` (not `archflow-skill/`).
2. The frontmatter is intact — the first line of the file must be `---`.
3. You're using a Claude Code version that supports skills (`claude --version` ≥ recent 2026 build).

## Using the skill effectively

The skill's frontmatter description explicitly triggers on "working in the ArchFlow repository". Claude will load it when:

- The current directory looks like ArchFlow (FastAPI `app/api/v1/*.py`, `frontend/src/pages/*.tsx`, etc.)
- The user's prompt mentions ArchFlow patterns (workspaces, diagrams, objects, connections, fanout, drafts).

You can force-load it in a session with:

```
/skill archflow-developer
```

(or whatever the equivalent slash command is in your Claude Code build).

## Updating

This repo and the upstream copy in [`ArchFlow/docs/claude-skills/archflow-skill/SKILL.md`](https://github.com/TheAlexPG/ArchFlow/blob/main/docs/claude-skills/archflow-skill/SKILL.md) are kept in sync. When ArchFlow's conventions change materially, both files get updated together. PRs against either copy are welcome — please cross-link them so we don't drift.

## License

AGPL-3.0, matching the upstream ArchFlow project. See [`LICENSE`](./LICENSE) for the full text.
