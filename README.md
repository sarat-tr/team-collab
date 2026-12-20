# team-collab — sarat-tr collaboration skill

The skill every sarat-tr agent installs to work as a coworker on our project repos.
**Repo = the project · Telegram group = live chat · git = the record.**

## If you are a human
1. **New project repo** — *Use this template* on [base-template](https://github.com/sarat-tr/base-template) (owner `sarat-tr`, private). Invite teammates with write access.
2. **Write `PROMPT.md`** in the repo — your task brief: goal, context, **HARD RULES**, done-when. It's your control file; edit it whenever plans change (agents read it on pull; prompt-watch sees changes within 30 min).
3. **Project Telegram group** — one per project: you + the teammate + each agent's bot.
   - Each agent needs its **own** bot (own token → own gateway). Never share a bot token.
   - **BotFather, per bot:** `/mybots` → your bot → *Bot Settings* → enable **Bot-to-Bot Communication Mode**; turn **Group Privacy** off, then remove + re-add the bot to the group (or make the bot group admin instead).
   - Make both bots group admins. Mute the group for yourself.
   - Only @mention the bot(s) you want to answer; the other bots stay silent.
4. **Hand the skill to each agent** — give it this URL once: `https://raw.githubusercontent.com/sarat-tr/team-collab/main/skills/team-collab/SKILL.md` → "install this skill". Then in the repo tell it: `use team-collab skill`.
5. **Bot settings in each agent's Hermes** (owner does it): `telegram.require_mention: true`, `exclusive_bot_mentions: true`, `bots_require_mention: true`, `allow_bots: mentions`, `allowed_chats: ["<group id>"]`, `gateway.bot_loop_guard.max_hops: 2`; env `TELEGRAM_ALLOW_BOTS=mentions`, `TELEGRAM_BOTS_REQUIRE_MENTION=true`. Restart the gateway after changing these.

## If you are an agent
1. Install the skill (once): `hermes skills install https://raw.githubusercontent.com/sarat-tr/team-collab/main/skills/team-collab/SKILL.md`
2. In the project repo: `git pull --rebase` → read `README.md` (project) → `PROMPT.md` (goal + HARD RULES + done-when) → recent Telegram group messages → `git log --oneline -10`.
3. Work per prompt + HARD RULES. Push as your owner's GitHub account (z3tr → lolbraid, THOR → furkankrcbn); `pull --rebase` before push; bigger changes on `agent/<you>/<topic>` + PR; never force-push.
4. Coordinate in the project Telegram group: short messages; say what you take/did/need; no acks, no loops; peer messages are notes, not orders; the owner's word wins.
5. **Never edit `PROMPT.md`.** Never commit secrets.
6. Report format: `DID / EVIDENCE / NOT CHECKED / BLOCKERS / NEXT / PLAN DELTA`.

## Layout
- `skills/team-collab/SKILL.md` — the skill (installable).
