Tokens and MCP connections, webhooks, groups, panel accounts, and the audit log. Every path starts with `/api/v1`.

| Endpoint | Permission | What it does |
|---|---|---|
| `GET /accounts` | `tokens:manage` | Admin panel accounts |
| `POST /accounts/invite` | `tokens:manage` | Make a code that creates a panel account |
| `PATCH /accounts/{name}` | `tokens:manage` | Change an account's groups |
| `DELETE /accounts/{name}` | `tokens:manage` | Delete an account and end its sessions |
| `POST /accounts/{name}/reset` | `tokens:manage` | Make a code that sets a new password for an account |
| `GET /audit` | `tokens:manage` | What tokens and accounts changed, newest first |
| `GET /groups` | `tokens:manage` | Groups from config.yml and every permission |
| `GET /tokens` | `tokens:manage` | Every token: from config.yml and issued in game or here |
| `POST /tokens` | `tokens:manage` | Issue a token, or with `kind` `mcp` an MCP connection with its setup |
| `DELETE /tokens/{name}` | `tokens:manage` | Revoke a token made in game or here |

Nobody hands out a permission they lack: a token or an account with `tokens:manage` grants only what it has itself.

## Tokens and MCP connections

`POST /tokens` takes `name`, `scopes` (groups or permissions), `expiresInDays`, and `kind`: `token`, the default, or `mcp`. The answer holds the token once. An `mcp` token's answer also holds `setup`: for each client (`claude`, `codex`, `cursor`, `opencode`, and `plain` for any other) and each scope (`user` for every project, `project` for one), the `command` to run or the `file` and its `content`, with `gitignore` naming a file that holds the token. The setup points at `apiUrl` from the request, else `http.publicUrl`, else the address the request came to. `GET /tokens` shows each token's `kind`. See [MCP](MCP).

```sh
curl -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  https://mc.example.com/worldapi/api/v1/tokens \
  -d '{"name": "claude-laptop", "scopes": ["viewer"], "kind": "mcp", "apiUrl": "https://mc.example.com/worldapi/api/v1"}'
```

## Webhooks

| Endpoint | Permission | What it does |
|---|---|---|
| `GET /webhooks` | `webhooks:manage` | Every webhook: from config.yml and made in game, in the panel, or here |
| `POST /webhooks` | `webhooks:manage` | Make a webhook: events to Discord, Slack, Telegram, Teams, Google Chat, or any URL as JSON |
| `GET /webhooks/options` | `webhooks:manage` | What a webhook can be: formats, languages, topics, and the messages it may reword |
| `POST /webhooks/telegram/chats` | `webhooks:manage` | Find the chats a Telegram bot can write to |
| `PATCH /webhooks/{name}` | `webhooks:manage` | Change what a webhook gets, its language or words, or pause it |
| `DELETE /webhooks/{name}` | `webhooks:manage` | Delete a webhook |
| `POST /webhooks/{name}/test` | `webhooks:manage` | Send a webhook a test message |

`POST /webhooks` takes `name`, `format` (`json`, `discord`, `slack`, `telegram`, `teams`, or `google_chat`), `url`, or `botToken` and `chatId` for Telegram, `topics`, `permissions`, `language`, and `messages`. It sends a test message unless `test` is `false`, and the answer says whether it arrived. A `json` webhook's answer holds its signing `secret`, once. URLs and bot tokens never show in full afterwards.

```sh
curl -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  https://mc.example.com/worldapi/api/v1/webhooks \
  -d '{"name": "deaths", "format": "discord", "url": "https://discord.com/api/webhooks/…", "topics": ["player.death", "entity.boss_killed"], "language": "en"}'
```

A webhook gets only permissions its maker has, and changing or deleting one needs every permission it holds. One made here needs an `https://` address and can't post to the server's machine or a private network unless `webhooks.allowPrivateAddresses` allows it (400 `private_address`). WorldAPI keeps at most 50 made webhooks (409 `too_many_webhooks`), each with at most 64 topics (400 `too_many_topics`). A test needs every permission the webhook holds and goes out once every 10 seconds per webhook. Webhooks from `config.yml` change only there. [Webhooks](Webhooks) covers the services, the events, the wording, and how to check a JSON webhook's signature.

## Panel sign-in

The admin panel calls the same API with a session cookie instead of a token. These endpoints aren't in the OpenAPI document:

| Endpoint | What it does |
|---|---|
| `GET /auth/status` | Whether the panel has an account yet, WorldAPI's version, and whether the connection is secure |
| `GET /auth/me` | Who's calling and the permissions they come to; answers for tokens too |
| `POST /auth/setup` | Takes a code from `/worldapi admin` or an invite, with a password, and signs in |
| `POST /auth/login` | Signs in with a name and a password |
| `POST /auth/password` | Changes your password |
| `POST /auth/logout` | Ends the session |

The cookie is HttpOnly and SameSite=Strict, and every write it carries must also send `X-WorldAPI-Panel: 1`, or WorldAPI answers `403 csrf`. Another site can't act through it.

Next: [WebSocket](WebSocket).
