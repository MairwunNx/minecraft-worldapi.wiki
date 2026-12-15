Anyone may read what you open to visitors. Everything else takes a token or a panel account, and each one can do only what its permissions say.

## Make a token in game

1. Run `/worldapi token create <name>`. A chest menu opens.
2. Click the groups you want.
3. Pick a lifetime: never, 1, 7, 30, or 90 days.
4. Press “Create token”. The token shows up once in your chat as “[Click to copy]”.

Clients send it as `Authorization: Bearer <token>`. The admin panel’s Tokens page makes tokens too.

## Two kinds of token

- **Token**, for sites, bots, scripts, and dashboards. You get the token and nothing else.
- **MCP connection** (kind `mcp`), for an AI agent. It works like any token, and comes with a ready setup for Claude Code, Codex, Cursor, OpenCode, or any MCP client, for every project or one. Make it with `/worldapi mcp <name> [group]`, in the panel under Tokens → New token → AI agent (MCP), or with `POST /tokens` and `"kind": "mcp"`. [MCP](MCP) walks through it.

Both kinds take the same groups and permissions, show once, and are revoked the same way.

## Commands

Every command needs `worldapi.admin`, which operators have.

| Command | What it does |
|---|---|
| `/worldapi` | Opens a menu with all of the below: state, panel code, tokens, accounts, groups, reload |
| `/worldapi admin [group]` | A code for the admin panel: your first account, or a new password for yours |
| `/worldapi token create <name>` | Opens the token menu |
| `/worldapi token list` | Every token with its permissions and expiry |
| `/worldapi token revoke <name>` | Stops a token at once, open WebSocket connections included |
| `/worldapi mcp <name> [group]` | An MCP connection for an AI agent, with a copy button per client, `viewer` unless you name a group |
| `/worldapi webhook` | Your webhooks, and buttons to connect Discord, Slack, Telegram, Teams, or Google Chat: see [Webhooks](Webhooks) |
| `/worldapi reload` | Applies `config.yml` without a restart |
| `/worldapi status` | Shows what’s running |

## Groups

A token or an account lists permissions and groups. Four groups come ready. Change them or add your own in `auth.groups`.

| Group | Gets |
|---|---|
| `viewer` | Everything a site or a curious agent reads: the server, worlds, players with their places and inventories, events, chat |
| `moderator` | `viewer`, plus the console log, the command catalog, player changes, kicks, bans, and the whitelist. It sees operators but can’t make them |
| `admin` | Everything but writing files, Java scripts, and programs on the host, webhooks included |
| `owner` | Everything |

## Permissions

| Permission | Grants |
|---|---|
| `server:read` | The server, worlds, blocks, entities, plugins, and performance |
| `players:read` | Players, statistics, advancements, sessions, and leaderboards |
| `players:private` | Coordinates, inventories, ender chests, containers, and death places, and with `files:read` a world’s player files. See [Files](API-Files#player-files) |
| `events:read` | The event history and the live feed |
| `chat:read` | Chat in the history and the live feed. Private messages need `logs:read` |
| `logs:read` | The console, players’ commands, and files under `logs/` |
| `system:read` | The host: memory, swap, disk, CPU, and container limits |
| `world:write` | Time, weather, rules, the border, blocks, containers, entities, explosions, lightning, sounds, particles |
| `players:write` | Teleports, messages, player state, inventories, effects, advancements |
| `players:moderate` | Kicks, bans, the whitelist, the operator list, vanished players, and IP addresses |
| `server:console` | Console commands, the command catalog, and making operators. It reaches as far as `owner` |
| `commands:read` | The command catalog: every command with its plugin, description, and usage, without running any |
| `server:control` | Saving, restarting, stopping, and world seeds |
| `files:read` | Server files: configs, worlds, plugins, and every other file but WorldAPI’s own and those in `files.hidden`. See [Files](API-Files) |
| `files:write` | Changing server files. Only `owner` has it unless you add it to a group |
| `tokens:manage` | Tokens, MCP connections, panel accounts, and the audit log |
| `webhooks:manage` | Webhooks: making, changing, testing, and deleting them. A webhook gets only permissions its maker has |
| `code` | Java scripts. Only `owner` has it |
| `host:execute` | Code on the host: shell commands, and writing, moving, or deleting jars and other programs, with `files:write`. Only `owner` has it |

Nobody hands out more than they have: an `admin` can’t make an `owner` token. `GET /api/v1/auth/me` tells a client what its token comes to.

`commands:read` came in 4.1.0. A config that lists its own groups gets it only where you add it. The default `moderator`, `admin`, and `owner` have it, while `viewer` and anonymous visitors don’t. A monitoring token built on `viewer` stays as it was.

`webhooks:manage` came in 4.3.0. WorldAPI gives it to `admin` and `owner` on its own while they list exactly what 4.2 shipped, and your config.yml stays as it is. If you changed either group, add `"webhooks:manage"` yourself.

`host:execute` came in 4.8.0. WorldAPI gives it to `owner` on its own while the group lists exactly what an earlier release shipped. `admin` never gets it. If you changed `owner`, add `"host:execute"` yourself. The default lines read:

```yaml
auth:
  groups:
    admin: ["server:read", "players:read", "players:private", "events:read", "chat:read", "logs:read", "system:read", "world:write", "players:write", "players:moderate", "server:console", "commands:read", "server:control", "files:read", "tokens:manage", "webhooks:manage"]
    owner: ["server:read", "players:read", "players:private", "events:read", "chat:read", "logs:read", "system:read", "world:write", "players:write", "players:moderate", "server:console", "commands:read", "server:control", "files:read", "files:write", "tokens:manage", "webhooks:manage", code, "host:execute"]
```

Tokens from 2.x keep working: `read` means `viewer`, `write:world` and `write:players` mean `world:write` and `players:write`, and `admin` is the group.

## Tokens in config.yml

For automated setups, tokens can also live in `config.yml`. Make each one 64 random hex characters, for example with `openssl rand -hex 32`:

```yaml
auth:
  tokens:
    - name: site
      token: "<64 random hex characters>"
      scopes: [viewer]
    - name: agent
      token: "<another one>"
      scopes: [viewer, "world:write", "players:write"]
      rateLimit: { requestsPerMinute: 600, burst: 100 }
```

`/worldapi reload` applies them. A token from the config can’t be revoked from the menu: remove it from the file.

## What visitors without a token see

`auth.anonymous.endpoints` lists the paths visitors may read. They can never write. `privacy.anonymous` keeps coordinates, inventories, IP addresses, and chat from them, all off by default. `websocket.anonymousTopics` lists the live topics they may follow. See [Configuration](Configuration).

Next: [Admin panel](Admin-panel).
