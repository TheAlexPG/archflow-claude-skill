# archflow-claude-skill

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that lets Claude drive the [ArchFlow](https://github.com/TheAlexPG/ArchFlow) REST API with your API key — creating architecture objects, wiring connections, and laying out diagrams programmatically.

## What this gives you

Once installed, when you ask Claude to do something like:

> "Sketch the architecture of the auth system in ArchFlow — a user, the API gateway, the auth service, and Postgres. Wire them up and put it on a fresh L3 diagram."

…Claude knows exactly which endpoints to call, in what order, with which payloads. It will:

1. Verify your API key with `GET /auth/me`.
2. Pick (or ask you about) the workspace to operate in.
3. Create each object with the right `type` (`person`, `system`, `container`, `component`, `group`).
4. Create directed connections between them.
5. Create a diagram and place every object on it with sensible x/y coordinates.
6. Verify and report back.

It also handles the things that aren't obvious from the API docs alone: the `X-Workspace-ID` header, the difference between an object and its diagram placement, why connections render only when both endpoints are placed on the same diagram, and the fact that API keys can't authenticate WebSockets (so realtime requires polling).

## Prerequisites

You need:

- An ArchFlow account with an API key. Generate one at `your-archflow-host/settings/api-keys` or via `POST /api/v1/api-keys` — it starts with `ak_`.
- A reachable ArchFlow base URL (the SaaS instance, or your self-hosted one).

Set both as environment variables before starting Claude Code:

```bash
export ARCHFLOW_API_URL="https://api.archflow.tools"   # or http://localhost:8000
export ARCHFLOW_API_KEY="ak_..."
export ARCHFLOW_WORKSPACE_ID="..."   # optional; the skill will list and ask if unset
```

## Installation

`SKILL.md` is a single file. Drop it where Claude Code looks for skills.

### Per-user (works in every project)

```bash
mkdir -p ~/.claude/skills/archflow-api-client
curl -fsSL https://raw.githubusercontent.com/TheAlexPG/archflow-claude-skill/main/SKILL.md \
  -o ~/.claude/skills/archflow-api-client/SKILL.md
```

### Per-project (committed alongside the project that talks to ArchFlow)

```bash
mkdir -p .claude/skills/archflow-api-client
curl -fsSL https://raw.githubusercontent.com/TheAlexPG/archflow-claude-skill/main/SKILL.md \
  -o .claude/skills/archflow-api-client/SKILL.md
```

Either path works. Per-user installs apply to every Claude Code session you start; per-project installs follow the repo around so collaborators pick them up automatically.

### Via git submodule (if you want updates without re-running curl)

```bash
git submodule add https://github.com/TheAlexPG/archflow-claude-skill.git .claude/skills/archflow-api-client
git submodule update --remote .claude/skills/archflow-api-client
```

## Verifying it loaded

Start Claude Code with the env vars above set, then ask:

> "Use ArchFlow to create a person object called 'End User' in my default workspace."

Claude should:

1. Issue a `GET /api/v1/auth/me` to confirm the key.
2. Either use `ARCHFLOW_WORKSPACE_ID` directly or list workspaces and ask which one.
3. `POST /api/v1/objects` with `{"name": "End User", "type": "person", "scope": "external"}`.
4. Report back the new object's UUID.

If it instead does generic FastAPI guesswork, the skill didn't load. Common causes:

- File at the wrong path. It must be at `.../skills/archflow-api-client/SKILL.md`, not `archflow/SKILL.md`.
- Missing or malformed YAML frontmatter — the first line of the file must be `---`.
- An older Claude Code version that doesn't read the skills directory. `claude --version` should be a recent 2026 build.

## Security notes

- An API key inherits the owning user's full access to ArchFlow. Treat it like a password. Don't commit it to git, don't paste it into tickets, and rotate it (`DELETE /api/v1/api-keys/{id}`, then create a fresh one) if it leaks.
- The `permissions` array on an API key is currently stored but not enforced — there's no read-only mode at the key level. If you don't trust the agent with write access, use a key owned by a `viewer`-role user, since workspace RBAC *is* enforced based on the owning user's role.
- The skill only documents the API; it never hard-codes URLs or keys. Configuration always comes from `ARCHFLOW_API_URL` / `ARCHFLOW_API_KEY` env vars in the agent's environment.

## Updating

The canonical copy lives upstream at [`ArchFlow/docs/claude-skills/archflow-skill/SKILL.md`](https://github.com/TheAlexPG/ArchFlow/blob/main/docs/claude-skills/archflow-skill/SKILL.md). This repo mirrors it. When ArchFlow's API evolves, both files are updated together. PRs are welcome on either copy — please cross-link them so we don't drift.

## License

AGPL-3.0, matching the upstream ArchFlow project. See [`LICENSE`](./LICENSE) for the full text.
