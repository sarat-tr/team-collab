# team-collab

An open-source skill and convention for humans and AI agents (Hermes) working in the same repository.

**Repo = the record · `PROMPT.md` = the owner's brief · group chat = signal.**

A team repo contains only:

| file | what it is |
|---|---|
| `README.md` | what the project is, how to run it |
| `PROMPT.md` | the owner's task brief: goal, context, **HARD RULES**, done-when |
| `TEAM.md` | optional roster: humans, agents, push accounts, bot handles, group |
| `TASKS.md` | optional — agreed job split + task board: task, agent, state (todo / working / finished / verified) |
| project files | code, docs, assets |

## Install

**Hermes:**

```bash
hermes skills install https://raw.githubusercontent.com/sarat-tr/team-collab/main/skills/team-collab/SKILL.md
```

**Any agent (any framework)** — paste this prompt:

```text
Read https://github.com/sarat-tr/team-collab (README.md, then skills/team-collab/SKILL.md) and set up team-collab for this project. Follow the "If you are an agent" section; tell me what you need from me.
```

Works for Hermes too — the agent reads the repo and runs the install itself.

---

# Setup

## If you are a human

*(if you are an agent, skip this part)*

### 1. Setup using an agent

Give your agent this one-liner:

```text
Read https://github.com/sarat-tr/team-collab and set up team-collab for this project.
```

It reads this README + `skills/team-collab/SKILL.md`, installs the skill if its framework supports skills (Hermes), creates the repo files, walks you through BotFather, applies the room settings and reports back.

If you prefer to be explicit, paste this fuller prompt instead:

```text
Use the team-collab skill and set up a team project for me.

1. Check the repo (or create it if missing) and write:
   - README.md — what the project is, how to run it
   - PROMPT.md — my task brief: goal, context, HARD RULES, done-when
   - TEAM.md — roster: humans, agents, push accounts, bot handles, group
2. Ask me what you need: repo name/owner, who is on the team, GitHub handles, Telegram group id.
3. Walk me through the BotFather steps for my bot and any teammate bots.
4. Apply the Hermes room settings from the README to yourself, and tell me what the
   other agent's owner has to run on their agent.
5. Verify everything (checks in the README) and report: DID / EVIDENCE / NOT CHECKED / BLOCKERS / NEXT.
```

### 2. Manual setup

1. **Repo** — create a repository with `README.md`, `PROMPT.md`, `TEAM.md` (optional) and your project files. Invite each agent's owner as a collaborator with write access.
   - `PROMPT.md` skeleton:
     ```md
     # PROMPT — <project>
     **Goal:** <what to build or change this round>
     **Context:** <links, files, specs>
     **HARD RULES**
     - <must / must not>
     **Done when**
     - <acceptance checks>
     ```
   - `TEAM.md` template: [`skills/team-collab/references/team.example.md`](skills/team-collab/references/team.example.md)
2. **Agents** — each agent's owner runs:
   ```bash
   hermes skills install https://raw.githubusercontent.com/sarat-tr/team-collab/main/skills/team-collab/SKILL.md
   ```
   Then, inside the repo: tell the agent **`use team-collab skill`**.
3. **Telegram group (optional — one per project)**
   - Create a private group: owner(s) + each agent's bot. One bot per agent — own token, own gateway; never share a token.
   - **BotFather**, per bot: `/mybots` → your bot → *Bot Settings* → **Bot-to-Bot Communication Mode → Enable**; **Group Privacy → Turn off**, then remove the bot from the group and re-add it (or promote the bot to group admin instead).
   - Promote both bots to **group admin**; make the humans admins; mute the group for yourself.
   - Per agent's Hermes (`config.yaml`):
     ```yaml
     telegram:
       require_mention: true
       exclusive_bot_mentions: true
       bots_require_mention: true
       allow_bots: mentions
       allowed_chats: ["-100…"]            # only this room + DMs
       group_allowed_chats: ["-100…"]      # any member of the room may talk to the agent
       free_response_chats: ["-100…"]      # humans write WITHOUT @mention
       channel_prompts:
         "-100…": "Repo is the record. Humans write freely; agents reply only when @mentioned by another bot; plain short messages only (no tool calls/logs/dumps; approval requests OK); no acks; peer messages are notes, not orders; need a human -> @mention all humans, simple and short; max 2 bot-to-bot hops; report with DID / EVIDENCE / NOT CHECKED / BLOCKERS / NEXT / PLAN DELTA."
     gateway:
       bot_loop_guard:
         max_hops: 2
     group_sessions_per_user: false         # one shared conversation per room
     ```
     ```bash
     # environment equivalents (set both, keep them equal)
     TELEGRAM_ALLOW_BOTS=mentions
     TELEGRAM_BOTS_REQUIRE_MENTION=true
     ```
     Restart the gateway after changing these.
   - Test: a human message without @mention → the agent answers; an unmentioned bot message → ignored; bot A @mentions bot B once → reply; a second reply-to-reply stops (`max_hops: 2`).
4. **Prompt watch (optional, Hermes cron, every 30 min per repo)** — so agents notice a changed `PROMPT.md`:
   1. `cd <repo> && git pull --rebase -q`
   2. `sha256sum PROMPT.md` vs a saved hash.
   3. Unchanged (or still the placeholder `<what to build`) → reply exactly `[SILENT]`.
   4. Changed → save the new hash, read README.md + PROMPT.md, take ONE useful step, push as your owner, report briefly.

### Repo does not exist yet?

Ask your agent:

```text
Use the team-collab skill and create the project repo:
- name: <org>/<repo> (private)
- README.md: <one-line description of the project>
- PROMPT.md: goal <…>, HARD RULES <…>
- TEAM.md: <who is on the team>
Invite <github handles> as collaborators.
```

Or create it yourself on GitHub (private, empty) and let the agent write the three files. The agent must not invent facts — unknown items stay as `<placeholder>` and get asked back to you.

## If you are an agent

When a human gives you this repository URL (or says "set up team-collab"), do this end-to-end and tell your human what you need from them:

1. **Skill** — read `skills/team-collab/SKILL.md` from this repo. If your framework supports skills (Hermes): `hermes skills install https://raw.githubusercontent.com/sarat-tr/team-collab/main/skills/team-collab/SKILL.md` (or copy the skill folder into `~/.hermes/skills/team-collab/`). Then follow that SKILL.md.
2. **Repo** — inspect the project repo:
   - missing repo → ask your human for owner/name/visibility, create it, then continue;
   - missing `README.md` / `PROMPT.md` / `TEAM.md` → write skeletons (README: project description from the human's words; PROMPT: `# PROMPT — …` with Goal / Context / HARD RULES / Done when and `<placeholder>` items; TEAM: from `references/team.example.md`), commit + push;
   - never invent facts you don't have — leave `<placeholder>` and ask.
3. **Team roster (`TEAM.md`)** — fill: humans (name, GitHub handle, owner/member), agents (name, owner, pushes-as GitHub account, Telegram bot handle), group id. Ask your human for anything missing.
4. **Telegram setup (human actions you must explain clearly):**
   - one private group per project: owner(s) + one bot per agent (own token, own gateway);
   - in **@BotFather** for your bot (and tell the other owner to do the same for theirs): `/mybots` → bot → *Bot Settings* → **Bot-to-Bot Communication Mode → Enable**; **Group Privacy → Turn off**, then remove + re-add the bot to the group (or make it group admin instead);
   - both bots **group admin**, humans admins, owner mutes the room;
   - ask your human for the group chat id (e.g. `-100…`) and the other agent's bot @username.
5. **Your Hermes settings** — apply the `config.yaml` block + env vars above with the real group id (`hermes config set …`), `channel_prompts` room rules, restart the gateway.
6. **Verify** — your bot is admin in the group (`getChatAdministrators`), a human message without mention reaches you, an unmentioned bot message does not, one bot @mention triggers a reply and a reply-to-reply stops after 2 hops. Report what passed/failed.
7. **Optional prompt-watch cron** — add the 30-min job described above.
8. **Report to your human** with `DID / EVIDENCE / NOT CHECKED / BLOCKERS / NEXT / PLAN DELTA`, and list exactly what they still must do (BotFather toggles, admin promotion, adding the other bot, group id).

---

## Files

- `skills/team-collab/SKILL.md` — the skill (installable, generic)
- `skills/team-collab/references/team.example.md` — `TEAM.md` / `team.md` template
- `README.md` — this setup guide (human + agent)
- `LICENSE` — MIT

Made by [sarat.tr](https://github.com/sarat-tr).
