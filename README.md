# maz-engineering

My rules for coding agents, in one place, for every repository and company. This repository is public: never add company details, customer data or secrets.

- [`AGENTS.md`](AGENTS.md): general rules. Agents load these in every session.
- [`design/`](design/SKILL.md): design system and UX rules. Loaded for UI work as the `maz-design` skill.
- [`backend.md`](backend.md): APIs, databases, jobs and payments. Read for backend work.
- [`devops.md`](devops.md): CI, deploys, secrets and monitoring. Read for DevOps work.

## Install

```bash
git clone git@github.com:mazghul/maz-engineering.git ~/Work/Skills/maz-engineering
ln -s ~/Work/Skills/maz-engineering/design ~/.claude/skills/maz-design
```

Then add this line to `~/.claude/CLAUDE.md`, so Claude Code loads the general rules in every session:

```text
@~/Work/Skills/maz-engineering/AGENTS.md
```

Run `git pull` in the folder to get the latest rules.

## Grow it

Send Claude a note, video or reel and say "add this to maz-engineering". It writes the rule in the right file, saves the source, commits and pushes.
