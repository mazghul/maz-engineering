# maz-engineering

My rules for coding agents, in one place, for every repository and company. This repository is public: never add company details, customer data or secrets.

- [`AGENTS.md`](AGENTS.md): general rules. Configure your agent below; cloning alone does not install them globally.
- [`design/`](design/SKILL.md): design system and UX rules. Loaded for UI work as the `maz-design` skill.
- [`backend.md`](backend.md): APIs, databases, jobs and payments. Read for backend work.
- [`devops.md`](devops.md): CI, deploys, secrets and monitoring. Read for DevOps work.
- [`state.md`](state.md): stale responses, optimistic rollback and concurrent edits.
- [`lessons.md`](lessons.md): turn references and failures into scoped, verifiable rules.

## Install

```bash
git clone git@github.com:mazghul/maz-engineering.git ~/Work/Skills/maz-engineering
mkdir -p ~/.claude/skills
ln -s ~/Work/Skills/maz-engineering/design ~/.claude/skills/maz-design
```

Then add this line to `~/.claude/CLAUDE.md`, so Claude Code loads the general rules in every session:

```text
@~/Work/Skills/maz-engineering/AGENTS.md
```

Run `git pull` in the folder to get the latest rules.

For Codex, add the following to your existing `~/.codex/AGENTS.md` (or your configured Codex home), preserving any existing rules:

```text
Read ~/Work/Skills/maz-engineering/AGENTS.md for Maz's shared defaults.
Resolve its companion files from ~/Work/Skills/maz-engineering/, not this project.
For UI work, read ~/Work/Skills/maz-engineering/design/SKILL.md.
```

This is an instruction to read files, not a Claude-style `@` import. Check for `AGENTS.override.md`, which takes priority over the global `AGENTS.md`.

**Verify in a fresh session:** ask the agent to list the instruction files it actually read and explain which rules win. For UI work, also ask it to read `design/SKILL.md` and name the motion interruption checks. In Claude, use `/memory` to inspect loaded instructions. Installation instructions were checked against [Claude's memory docs](https://code.claude.com/docs/en/memory) and [Codex's AGENTS.md docs](https://developers.openai.com/codex/guides/agents-md); cross-agent loading still needs this local check.

## Grow it

Send an agent a note, video or reel and say "add this to maz-engineering". It follows [`lessons.md`](lessons.md), saves the source and verification example, then reviews and publishes under `AGENTS.md`. Prefer a specific failure the agent missed over advice it already knows.
