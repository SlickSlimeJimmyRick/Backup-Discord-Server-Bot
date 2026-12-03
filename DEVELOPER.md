# Developer Guide – Discord Backup Bot

Notes for future me. Read this first when coming back to the project.

## What this is

A discord.py bot that backs up the **structure** of a Discord server (roles, categories, channels, permission overwrites, emojis, stickers, server settings) either directly into another server or via a small saved file. Public repo: `SlickSlimeJimmyRick/Server-Cloner-Bot`.

## Files

| File | Purpose |
|---|---|
| `bot.py` | The whole bot (single file, organized in sections, see below) |
| `requirements.txt` | `discord.py>=2.4`, `python-dotenv` |
| `.env` | **Secret, never commit.** Token + developer config (see `.env.example`) |
| `.env.example` | Template for `.env` |
| `.gitignore` | Excludes `.env`, `__pycache__/`, `*.json.gz` |
| `README.md`, `TOS.md`, `Privacy-Policy.md`, `license.md` | Public docs for GitHub (the repo's TOS file is named `TOS ("Terms Of Service").md`) |
| `DEVELOPER.md` | This file |

I run it with my batch starter (`BOT_TYPE=python`, `BOT_FILE=bot.py`).

## Configuration (`.env`)

```
DISCORD_TOKEN=...          # bot token (Developer Portal). If it ever leaks, reset it there.
OWNER_ID=...               # my Discord user ID, only this account can use /reset
RESET_SERVER_IDS=1,2,3     # test servers /reset is allowed to wipe (comma separated)
```
If `OWNER_ID` or `RESET_SERVER_IDS` is missing, `/reset` is disabled (a note prints at startup).

## Commands

| Command | Who | Notes |
|---|---|---|
| `/backup source target [emojis] [stickers] [settings]` | Owner/Admin of **both** servers | Live copy. Wipes the target. Server pickers use autocomplete. |
| `/backup-save server [include_images]` | Owner/Admin of that server | Sends a `.json.gz` file as an ephemeral reply. Bot keeps nothing. |
| `/backup-restore file target [emojis] [stickers] [settings]` | Owner/Admin of target | Validates the file, confirms, wipes target, rebuilds. |
| `/help` | Anyone | Static text. Doesn't mention `/reset`. |
| `/reset server` | Only `OWNER_ID`, only servers in `RESET_SERVER_IDS` | Registered **per guild** (not global), admin-only visibility, checked again at run time. Wipes and recreates a default "Blank Server". |

Command names must be **lowercase** (Discord rule; capital letters crash at startup). Slash commands re-sync on every start (`setup_hook`); changes can take a few minutes to show up in Discord.

## How `bot.py` is organized

1. **Config + limits** – env vars, size limits, snapshot format constants.
2. **Helpers** – `can_manage`, `map_overwrites`, `deletable_roles`, `blocked_roles`, `needs_community`, `why()` (readable error text).
3. **Server picker** – `server_choices()` autocomplete. Admin checks are cached 5 min (`ADMIN_CACHE`) only for suggestions. Commands always re-check live.
4. **`Run` class** – progress + failures (see below).
5. **Wipe** – `wipe_target()` deletes channels, roles, and optionally emojis/stickers.
6. **PART 1: live copy** – `backup_roles`, `create_channel`, `backup_channels`, `backup_settings`, `backup_emojis`, `backup_stickers`, `run_backup`.
7. **PART 2: backup files** – `snapshot_guild`, `pack_snapshot`, `sanitize_snapshot`, `load_snapshot`, then the restore functions (`restore_*`, `run_restore`) that mirror part 1 but read from the snapshot dict.
8. **`ConfirmView`** – shared confirm/cancel buttons for `/backup` and `/backup-restore`. Takes a `job(run)` function.
9. **Commands** – `/backup`, `/backup-save`, `/backup-restore`, `/help`.
10. **`/reset`** – only defined if `.env` is configured.

### Two parallel code paths (on purpose)
`/backup` copies straight from live Discord objects. `/backup-restore` rebuilds from a saved dict. They are separate copies of similar logic, because `/backup` was fully tested in production and I didn't want to refactor it. **If I change how something is copied (e.g. add a channel field), change BOTH paths and the snapshot.** Checklist for adding a new thing to copy:
1. Live copy function (part 1) and its step in `run_backup`
2. Read it in `snapshot_guild`
3. Validate it in `sanitize_snapshot` (never trust file contents)
4. Restore it (`restore_*` / `run_restore`)
5. Add it to `build_steps` if it deserves its own progress line
6. Bump `SNAPSHOT_VERSION` only if old files become unreadable

## The `Run` class (progress + problems)

- One DM message is **edited** as steps finish. Edits inside a step (`tick`) are throttled to once every ~3 seconds so progress never slows the work. Step changes always edit.
- A **new** message is sent at the end because edits don't send notifications.
- `run.fail(action, name, error)` collects problems. The final DM shows the first 6 and attaches `problems.txt` if there are more.
- If the user's DMs are closed, `dm_ok` turns False and everything keeps working silently (the ephemeral message tells them).
- Why DMs: the channel the command was run in gets deleted during the wipe, and interaction follow-ups only last 15 minutes.

## Why the wipe works the way it does

- **Role hierarchy:** even with Administrator, a bot can only delete/edit roles **below its own highest role**. Newly created roles always land at the bottom, so copying roles never needs the bot role on top, but *erasing* does. `blocked_roles()` finds roles the bot can't delete and the command refuses to start with a "drag my role above all others" message. Roles owned by other bots (`managed`) are ignored, nobody can delete those.
- **Roles are created highest → lowest** so the final order matches the source (new roles are inserted at the bottom).
- **Community-only channels** (stage, forum, announcement) are *deferred*: normal channels first, then settings (which may enable Community), then the deferred channels. If Community can't be enabled they are skipped and counted.
- Member-specific permission overwrites are skipped (members don't exist in the target).
- Server **name is never copied** (so the backup server keeps its own name).

## Backup file format (`SNAPSHOT_VERSION = 1`)

gzip-compressed JSON. Top level keys:

```
format, version, created, source_name, everyone_permissions,
roles[], categories[], channels[], settings{}, emojis[], stickers[], images{}, has_images
```
- IDs inside the file are the **source** server's IDs and only link things together (overwrite → role, channel → category). They are mapped to new IDs on restore.
- Permission values are integers (allow/deny bitfields). `"role": "everyone"` means @everyone.
- Images are base64 inside the JSON and only present when `include_images` was used.
- **Sizes (measured with fake data):** typical server ≈ 10 KB. A server at Discord's limits (250 roles, 50 categories, 450 channels, lots of overwrites) ≈ 96 KB structure-only. Images can't be compressed; the upload is capped at 9.5 MB (`MAX_UPLOAD_BYTES`), over that the images are dropped automatically.
- **Files are untrusted input.** `load_snapshot` caps decompression size (zip-bomb guard), checks format/version, then `sanitize_snapshot` rebuilds everything with clamped types/lengths. A restore file can still contain roles with Administrator, which is why the confirm message tells the user to only restore their own files.

## Discord rules that shaped the design (so I don't relearn them)

- Slash command names: lowercase, 1–32 chars, `-` and `_` allowed. Autocomplete must answer in ~3 seconds.
- Commands that take long must `defer()` within 3 seconds; follow-ups work for 15 minutes.
- Without the privileged **Server Members** intent the bot can't list members, so admin checks use `fetch_member` (REST). If the bot grows a lot, turn that intent on.
- A bot can only grant permissions it has itself (Administrator on the invite avoids this).
- Emoji/sticker counts and banner/splash depend on the server's boost level. Static and animated emojis have separate limits.
- Bot attachment limit ≈ 10 MB.
- Discord can't hide a command from everyone except one user with a bot token. `/reset` is guild-scoped + admin-only visibility + a runtime check on `OWNER_ID`. The runtime check is the real lock.
- Messages can't be copied/imported by bots (would need webhooks and would break Discord's rules), so messages are out of scope for good.

## Testing checklist

Tested in real Discord (before the 2026-12 additions): `/backup` copy + wipe, server picker, role-position check, `/reset`.
**Added afterwards, covered only by offline tests so far (file round-trip, hostile-file rejection, progress/problem messages) and still needing a real run:**

- [ ] `/backup` shows the DM progress message and edits it step by step
- [ ] The final DM arrives as a **new** message (notification) with the summary
- [ ] Problems list appears when something fails (e.g. try with a limited bot role), `problems.txt` attached when > 6
- [ ] `/backup-save` (structure only) → file ~10 KB for a normal server
- [ ] `/backup-save include_images:True` → emojis/stickers/icon included
- [ ] `/backup-restore` into a fresh test server (use `/reset` first), compare with the original
- [ ] `/backup-restore` with a wrong/corrupt file shows the friendly error
- [ ] `/backup-restore` with a file saved without images skips emojis/stickers with a clear note
- [ ] Closed DMs: command still finishes, ephemeral message explains
- [ ] `/help` looks right

## Ideas not done

- Zip format with images stored as binary (≈25% smaller than base64 inside JSON)
- Dry-run/preview mode that only lists what would be copied
- Cooldowns / a lock so two backups can't target the same server at once (currently nothing stops that)
- Slash-command localisation

## Gotchas / reminders

- The repo is **public**. `.env` must stay out of git. If it was ever committed, reset the bot token.
- The invite link in the README uses `permissions=8` (Administrator). Double-check it matches what I actually want to ship.
- If a Python error mentions `Permissions` unexpected keyword, a discord.py version difference is the likely cause. I stuck to flags that exist in 2.4+.
- Keep `README.md`, `TOS.md` and `Privacy-Policy.md` in sync with what the bot actually does (e.g. the privacy policy says nothing is stored on disk. If I ever add storage, update it first).
