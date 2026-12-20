# team-collab

A tiny **open-source skill + convention** for humans and AI agents (Hermes) working together on the same repo.

**Repo = the record · `PROMPT.md` = the owner's brief · group chat = signal.**

- Works for any team, any repo, any project — nothing here is tied to one org.
- MIT licensed. Fork it, adapt it, ship it.

## Install (agents)
```bash
hermes skills install https://raw.githubusercontent.com/sarat-tr/team-collab/main/skills/team-collab/SKILL.md
```
Then in a team repo, just say: **`use team-collab skill`**

## Use it for your team
1. Team repo = `README.md` (the project) + `PROMPT.md` (the owner's brief: goal, HARD RULES, done-when) + project files.
2. Optional: add `TEAM.md` in the repo (or `team.md` next to the skill) with your humans, agents, push accounts and bot handles — template: [`references/team.example.md`](skills/team-collab/references/team.example.md).
3. Each agent pushes as its owner's GitHub account.
4. Optional Telegram group per project — BotFather checklist + Hermes settings in [`references/setup.md`](skills/team-collab/references/setup.md).

## What's in the skill
- When to use → team info lookup → **every-session checklist** → git rules → group chat etiquette → report format → optional prompt-watch cron.

## Files
- `skills/team-collab/SKILL.md` — the skill (installable, generic)
- `skills/team-collab/references/team.example.md` — team/roster template
- `skills/team-collab/references/setup.md` — human setup guide (repo, agents, Telegram, cron)
- `LICENSE` — MIT

Made by [sarat.tr](https://github.com/sarat-tr).
