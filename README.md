# Bandar (bkp) Discord Bot

Prefix-only Discord bot with channel authorization and random NSFW gacha commands.

## Commands

- `b.help` (or `b.h`) displays the help embed guide with all commands, options, and model list.
- `b.nsfw` toggles bot authorization for the current channel (requires `Manage Channels`).
- `b.34gacha` / `b.34g [tags...]` fetches one random Rule34 post with optional filters (or fully random if empty).
  - Examples:
    - `b.34g 2girls blue_hair`
    - `b.34g -ai_generated`
    - `b.34g sort:score`
    - `b.34g rating:safe` (also `rating:questionable`, `rating:explicit`)
  - Other Rule34 tag operators/filters are passed through as-is.
- `b.danbooru` / `b.db` / `b.dg [tags...]` fetches one random Danbooru post with optional tags.
  - Examples:
    - `b.db 1girl blue_hair rating:general`
    - `b.db 2girls yuri`
    - `b.dg hololive shiori_novella`
  - Supports Danbooru tag syntax (rating:, order:, -exclude, etc.)
  - Automatically filters AI-generated content
- `b.nhgacha` / `b.nh [query] [--sort <popular|recent>]` fetches random nHentai doujin.
- `b.poigacha` / `b.poi [query]` fetches random Nekopoi video/hentai post.
- `b.gacha` picks a random platform (Rule34, nHentai, or Nekopoi) and fetches.
- `b.again` (or `b.ulang`) repeats your previous command in the same channel.
  - Example: `b.db yuri` then `b.again` runs `b.db yuri` again.
  - Tracked per user per channel; `again` itself is never stored, so it can't loop.
  - If there is no previous command, the bot replies with a notice instead.
- `b.ping` shows the message roundtrip and Discord API latency.

## Self-Destruct (Nuke)

Emergency command that deletes **all channels** (including all messages) and **all deletable roles** in the server. Protected by multiple layers:

1. `b.nuke` — only executable by **Server Owner** or members with **Administrator** permission. Bot then requests nuclear code via **DM**.
2. Send **kode nuklir** to bot DM. DM message auto-deleted. Bot immediately reports **CORRECT** or **INCORRECT** (via DM and server channel); 3 wrong attempts cancels the process.
3. After correct code, bot asks for confirmation: run `b.nuke confirm`.
4. Bot runs a **10-second countdown** cancellable anytime with `b.nuke abort` (or `b.abort`).

Role `@everyone`, bot/integration-managed roles, and roles above the bot's highest role are not deleted.

Nuclear code is **secret** and not shown in help/README. Set via `nukePassword` in `config.json`, or more securely via environment variable `NUKE_PASSWORD`. Verification session expires in 2 minutes.

## Purge Messages

Command to delete **N latest messages** in channel (max 1000). Uses the same security mechanism as nuke:

1. `b.purge <count>` — Only **Server Owner** or **Administrator**. Bot will asking purge password via **DM**.
2. Send **purge code** to bot DM. DM auto-deleted. Bot reports **CORRECT**/**INCORRECT** (DM + channel); 3 wrong attempts cancels.
3. After correct code, bot asks "sure?" → run `b.purge confirm`.
4. **Countdown 10 sec** (can canceled `b.purge abort` / `b.abort`) → delete message.

Message >14 days cannot mass delete (Discord limit). Purge code is separate from nuke: `purgePassword` in config.json or env `PURGE_PASSWORD`.

## Nuke Setup

1. **Set nuclear code** (select one):
   - **Environment variable** (recommended):
     ```bash
     export NUKE_PASSWORD="your-secret-code"
     ```
   - **Or in `config.json`**:
     ```json
     {
       "nukePassword": "your-secret-code"
     }
     ```
   - If not set, nuke feature is disabled and `b.nuke` will reject.

2. **Set purge code** (select one, separated from nuke):
   - **Environment variable** (recommended):
     ```bash
     export PURGE_PASSWORD="your-purge-code"
     ```
   - **Or in `config.json`**:
     ```json
     {
       "purgePassword": "your-purge-code"
     }
     ```
   - If not set, purge feature is disabled and `b.purge` will reject.

3. **Make sure bot have permission**:
   - `Manage Channels` — required to delete channels.
   - `Manage Roles` — required to delete roles.
   - `Send Messages` & `View Channel` — for sending replies & notifications.
   - Practically: give bot **Administrator** role.

3. **User must allow DM** from server member (Settings → Privacy → "Allow direct messages from server members"), because nuclear code sent via DM.

4. **Restart bot** after changing config/env:
   ```bash
   npm start
   ```

## Requirements

- Node.js 20+
- Discord bot token
- Rule34 API credentials (`user_id` and `api_key`) from https://rule34.xxx/index.php?page=account&s=options
- **Danbooru (optional)** — no credentials needed for anonymous access. For higher rate limits, create an account at https://danbooru.donmai.us and add `danbooruLogin` and `danbooruApiKey` to `config.json`.
- Discord Developer Portal intents:
  - `MESSAGE CONTENT INTENT` enabled
  - `DIRECT MESSAGES` intent is requested in code (no portal toggle needed) — required for bot to receive nuclear code via DM.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Fill `config.json` values.
3. Run:
   ```bash
   npm start
   ```

## Notes

- Prefix is forced to `b.`.
- Gacha commands only work in channels enabled via `b.nsfw`.
- Rule34 API now requires authentication; bot will fail startup if credentials are missing.
- **Danbooru API works without authentication** (anonymous access with rate limits). Optional: add `danbooruLogin` and `danbooruApiKey` to config.json for higher limits.
- Video posts are sent as direct media URLs in message content instead of file uploads.
