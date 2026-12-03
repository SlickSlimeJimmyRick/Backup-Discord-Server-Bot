# Discord Backup Bot

A Discord bot built with discord.py that backs up the **structure** of a server, either by copying it straight into another server or by saving it to a small file you can restore later.

## ✨ What it copies

- Roles (permissions, colors, hoisting, mentionability, order)
- Categories, text channels, voice channels, announcement, stage and forum channels
- Channel and category permission overwrites for roles
- Custom emojis and stickers
- Server settings (icon, banner, invite splash, verification level, content filter, default notifications, AFK settings, system messages, language, Community settings)

**Not copied:** messages, members and their roles, bans, webhooks, integrations, and the server name. Discord doesn't allow bots to copy these.

## 📜 Commands

| Command | What it does |
|---|---|
| `/backup` | Copies one server into another. **The target server is erased first.** |
| `/backup-save` | Saves a server's structure to a small file and sends it to you. |
| `/backup-restore` | Rebuilds a saved file inside a server. **The target server is erased first.** |
| `/help` | Shows a short usage guide inside Discord. |

Servers are picked from a list (servers the bot is in where you are the owner or an Administrator), so you never need to copy a server ID.

`/backup` and `/backup-restore` also have optional switches: `emojis`, `stickers` and `settings` (all on by default).

### Keeping things from the erase
Before confirming, press **Keep some things…** to protect channels or roles in the target server from being erased. The bot shows dropdowns of the target server's channels and roles (with pages for big servers). Anything you pick is left completely untouched.

This is useful for a channel that has a **webhook**: webhooks belong to their channel, so keeping the channel keeps the webhook and its URL working. If you pick nothing, everything is erased as usual.

Good to know: if a kept channel's category is erased, the channel ends up outside any category (keep the category too to avoid that), and a kept item can end up next to a copied one with the same name.

### Progress and results
The bot sends one progress message to your DMs and edits it as each step finishes (roles, channels, settings, emojis, stickers). When it's done you get a separate message with a summary and a list of anything that couldn't be copied. Keep your DMs open.

### Backup files
`/backup-save` creates a compressed file (`.json.gz`).

- **Structure only (default):** about 10 KB for a typical server, and under roughly 100 KB even for a server at Discord's limits.
- **With images (`include_images`):** much larger, because emoji, sticker and icon images can't be compressed. The file must stay under about 10 MB, otherwise the images are left out.

The bot does **not** keep a copy of your file. Store it somewhere safe. Files made with images can restore emojis and stickers, files made without can't.

> **Only restore backup files you made yourself.** A file can contain roles with powerful permissions.

## 🚀 Getting started

1. **[Invite the bot to your server(s)](https://discord.com/oauth2/authorize?client_id=1370584760522510367&permissions=8&integration_type=0&scope=bot+applications.commands)**. It needs to be in the target server, and in the source server too if you use `/backup`.
2. In the **target** server, go to **Server Settings → Roles** and drag the bot's role **above all other roles**. Without this the bot can't erase the old roles, and it will tell you so instead of starting.
3. Run one of the commands above. A fresh, empty server works best as a target.

### Permissions
The invite link above gives the bot **Administrator**, which is the simplest option. If you prefer to give fewer permissions, the bot needs **Manage Roles, Manage Channels, Manage Expressions and Manage Server**, and it can only give roles/channels permissions that it has itself.

## ⚠️ Important

- The target server is **permanently erased** (channels, roles, emojis, stickers) before anything is copied. There's always a confirmation first that shows exactly what will be deleted and what you chose to keep.
- The source server is never changed.
- Stage, forum and announcement channels need **Community** enabled on the target. The bot tries to enable it automatically when the source had it. If it can't, announcement channels become normal text channels and stage/forum channels are skipped.
- Emoji, sticker, banner and splash limits depend on the target server's boost level.
- Only use this on servers you own or have permission to manage. Misuse may violate [Discord's Terms of Service](https://discord.com/terms).

## 📄 Legal

- [Terms of Service](./TOS.md)
- [Privacy Policy](./Privacy-Policy.md)
- [License](./license.md)

## 🛠️ For developers

See [DEVELOPER.md](./DEVELOPER.md) for how the project is organized, how to run it, and how to extend it.
