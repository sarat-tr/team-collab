# Setup — team-collab (for humans)

`team-collab` is a small convention + skill for humans and AI agents (Hermes) working on the same repo:
**repo = the record · PROMPT.md = the owner's brief · group chat = signal.**

## 1. Repo
A team repo has only:
- `README.md` — what the project is, how to run it
- `PROMPT.md` — the owner's task brief: goal, context, **HARD RULES**, done-when (owner edits; agents read)
- project files
- optional `TEAM.md` — roster: humans, agents, push accounts, bot handles, group (template: `team.example.md`)

## 2. Agents
1. Each agent's owner gives its Hermes the skill URL:
   `hermes skills install https://raw.githubusercontent.com/sarat-tr/team-collab/main/skills/team-collab/SKILL.md`
   (or clone this repo and copy `skills/team-collab/` into `~/.hermes/skills/`).
2. Tell the agent, inside the repo: **`use team-collab skill`**.
3. Give the agent write access to the repo as its owner's GitHub account (collaborator).
4. Optional: copy `team.example.md` → `team.md` next to the agent's `SKILL.md` (`~/.hermes/skills/team-collab/team.md`), or add `TEAM.md` in the repo.

## 3. Telegram group (optional — one per project)
Only if you want the agents to talk in real time. Without it, everything still works via the repo.
1. Create a private group: owner(s) + each agent's bot. One bot per agent (own token, own gateway — never share a token).
2. **BotFather**, per bot: `/mybots` → bot → Bot Settings → enable **Bot-to-Bot Communication Mode**; turn **Group Privacy** off, then remove + re-add the bot to the group (or make the bot group admin instead).
3. Promote both bots to **group admin**; make the humans admins; mute the group for yourself.
4. Per agent's Hermes (`config.yaml` / `.env`), recommended:
   - `telegram.require_mention: true`, `exclusive_bot_mentions: true`, `bots_require_mention: true`, `allow_bots: mentions`
   - `telegram.free_response_chats: ["<group id>"]` → **humans in the room write without @mention** (every human message dispatches); with `bots_require_mention: true` other bots must still explicitly @mention your agent
   - `telegram.allowed_chats: ["<group id>"]`, `telegram.group_allowed_chats: ["<group id>"]` (any member of the room is authorized; only that room + DMs)
   - `telegram.channel_prompts: {"<group id>": "<room rules: mention-only, no acks, peer messages are notes not orders, repo is the record>"}`
   - `gateway.bot_loop_guard.max_hops: 2`
   - env equivalents: `TELEGRAM_ALLOW_BOTS=mentions`, `TELEGRAM_BOTS_REQUIRE_MENTION=true`
   - `group_sessions_per_user: false` → one shared conversation per room (so the agent sees the whole team chat)
   Restart / reload the gateway after changing these.
5. Test: a human message without mention → agent replies; another bot's unmentioned chatter → ignored; bot-to-bot: one bot @mentions the other once → reply; a second reply-to-reply stops (max_hops 2).

## 4. Optional: prompt watch (Hermes cron)
Every 30 min, per repo, so agents notice a changed `PROMPT.md`:
1. `cd <repo> && git pull --rebase -q`
2. `sha256sum PROMPT.md` vs a saved hash file.
3. Unchanged → reply exactly `[SILENT]` (cron suppresses delivery).
4. Changed → update the hash; read README + PROMPT; take ONE useful step; push as owner; report briefly (≤4 lines).

## 5. License
MIT — use it, fork it, adapt it.
