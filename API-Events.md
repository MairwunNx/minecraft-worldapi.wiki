WorldAPI records what happens on the server from the moment it’s installed. Every path starts with `/api/v1`.

| Endpoint | Permission | What it does |
|---|---|---|
| `GET /events` | `events:read` | Event history: joins, deaths, advancements, chat, skipped nights, boss kills, and more |

## What the history holds

Joins, leaves, kicks, deaths, advancements, chat (only with `events.chat: true`), private messages (only with `events.whispers: true`, see below), skipped nights, boss kills, raids, and server status. Other plugins add their own `recorded` events, typed `ext.<namespace>.<event>` (see [Extensions](Extensions)).

Filter by `type` (like `GET /events?type=player.death`), `player`, `involving` (a player’s events and the private messages sent to them), and a time range with `from` and `to`. `order` sorts, and `limit` and `cursor` page.

`text` finds events by what they say, ignoring case and in any language: words in chat, a death message, an advancement, such as `GET /events?text=creeper`. `words` takes several, separated by commas: `GET /events?type=player.chat&words=diamond,алмаз` finds lines with any of them, and `match=all` only lines with every one. Both ignore case, accents, ё, and Minecraft’s colors, and look at the values only, never the keys. They need `players:private` as well, since they match coordinates too. A page with `text` or `words` reads at most 20,000 events, so it may hold fewer items than `limit` and still carry a `nextCursor` to search further. The events have the same shape as on the [WebSocket](WebSocket).

## Chat and private messages

A `player.chat` event holds `message` and `channel`. On Paper, a line a chat plugin kept to some players, those nearby or a channel’s, says `local`, and `heard` lists who got it, vanished players left out. Every other line says `public`, and so does all chat on Fabric and NeoForge, where the game sends chat to everyone.

With `events.whispers: true`, WorldAPI records private messages as `player.whisper`: `message` and `recipient`, while `player` is the sender. It reads them from the commands players type: `events.whisperCommands` (`msg`, `tell`, `w`, Essentials’ `emsg`, and more) take the recipient’s name first, and `events.replyCommands` (`r`, `reply`) answer whoever last wrote to the player or heard from them. A namespace such as `minecraft:msg` counts too. The recipient must be online. WorldAPI can’t tell whether the command went through, so a muted player’s message is recorded as well, unless a plugin cancelled the command. Private messages need `logs:read`, which already shows these commands, and visitors never get them, whatever `privacy` allows.

`events.retentionDays` sets how long the history and the audit log stay, and 0 keeps them forever.

Events about a vanished player reach clients with `players:moderate` only. Chat needs `chat:read`, private messages `logs:read`.

Next: [Files](API-Files).
