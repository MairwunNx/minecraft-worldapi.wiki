Everything lives in `plugins/WorldAPI/config.yml` on Paper, and `config/worldapi/config.yml` on Fabric and NeoForge, with a comment on every setting. `/worldapi reload` applies it without a restart.

A misspelled key is an error rather than a silent default. A failed reload keeps the old config and says why. A change under `http` or `cors` restarts the HTTP server, which drops open WebSocket connections. Clients reconnect.

## Sections

| Section | What it sets |
|---|---|
| `http` | Host, port (8110), base path (`/api/v1`), the public address, trusted proxies, the body size cap, and how long a request waits for the server thread |
| `cors` | Sites that may call the API from a browser |
| `auth` | Tokens, groups, and the paths visitors without a token may read |
| `rateLimit` | Requests per minute for visitors (per IP) and for tokens (per token) |
| `privacy` | Whether visitors see coordinates, inventories, IP addresses, and chat, all off by default |
| `websocket` | Client limits, queue size, sampling intervals, and the topics open to visitors |
| `events` | Chat recording and private messages’ (`whispers`, with the commands that send them), both off by default, and how many days to keep history (0 keeps it forever). See [Events](API-Events#chat-and-private-messages) |
| `webhooks` | Webhooks to chat services and your own URLs, and whether they may reach your network: see [Webhooks](Webhooks) |
| `extensions` | Other plugins’ data, and what of it visitors must not see anyway |
| `limits` | Caps on page size, fills, area reads, the undo journal, spawns, removals, search radii, file reads, backups, and more |
| `files` | Files `/files` and the panel never show, read, or write, as glob patterns in `hidden` (see [Files](API-Files#hiding-more)), and in `fetch` where `POST /files/fetch` may download from: `httpsOnly` (off) and `privateAddresses` (off), see [Files](API-Files#from-the-internet) |
| `panel` | The panel’s public address for links in game, and item icons |
| `scripts` | Java scripts, off by default |
| `shell` | `enabled` lets `host:execute` tokens run shell commands with `POST /server/shell`, off by default. Only someone on the host can turn it on: see [Server](API-Server#notes) |
| `database` | SQLite, PostgreSQL, or MySQL and MariaDB |
| `metrics` | `false` turns bStats off for WorldAPI, Paper only |

## A public site

A site in the browser needs its origin in `cors`:

```yaml
cors:
  allowedOrigins: ["https://example.com"]
```

What it may read without a token is `auth.anonymous.endpoints`. `*` matches one path segment, `**` any number:

```yaml
auth:
  anonymous:
    enabled: true
    endpoints:
      - /server
      - /players
      - /players/*
      - /leaderboards/*
```

## The public address

`http.publicUrl` is the address people reach the API at from outside, such as `https://mc.example.com/worldapi/api/v1`. The setup an MCP connection shows points there, so an AI client on another machine finds the server. Empty, WorldAPI guesses from the request, or uses `http://localhost:8110/api/v1` in game. `panel.publicUrl` is the panel’s own address, for the link `/worldapi admin` sends.

```yaml
http:
  publicUrl: https://mc.example.com/worldapi/api/v1
```

## Webhooks

```yaml
webhooks:
  enabled: true
  allowPrivateAddresses: false
  hooks: []
```

`enabled: false` stops every webhook and lets nobody make one. `allowPrivateAddresses: true` lets webhooks made in game, in the panel, or through the API post to this machine or the local network, such as a bot next to the server, and over plain `http://`. `hooks` lists webhooks you keep in the file. [Webhooks](Webhooks) has every field and an example.

## Limits for blocks

| Key | Default | What it caps |
|---|---|---|
| `limits.maxFillBlocks` | 32768 | Blocks one fill (`POST /worlds/{world}/blocks/fill`) may set |
| `limits.maxReadBlocks` | 32768 | Blocks one area read (`GET /worlds/{world}/blocks`) may cover. It runs on the server thread, so a bigger box costs a longer tick |
| `limits.undoBlocks` | 262144 | Blocks the undo journal keeps in memory until the server stops, across every change. The oldest changes drop out first. 0 keeps none, and nothing can be undone |

## Limits for files

[Files](API-Files) explains what each of these does to a call.

| Key | Default | What it caps |
|---|---|---|
| `limits.maxReadChars` | 262144 | Characters one `/files/read` answer holds. Longer files read in pages |
| `limits.fileBackups` | 10 | Earlier versions WorldAPI keeps of each file it changed |
| `limits.searchFiles` | 20000 | Files one `GET /files/search` looks at |
| `limits.searchBytes` | 268435456 | Bytes one search reads, 256 MiB |
| `limits.searchFileBytes` | 8388608 | A file larger than this, 8 MiB, isn’t grepped |
| `limits.maxBackupBytes` | 8388608 | A text file up to this size goes to the backups before `POST /files/operations` deletes or replaces it. A larger one goes for good |
| `limits.maxCopyBytes` | 1073741824 | Bytes one copy may take, 1 GiB, a folder counted whole |
| `limits.maxDownloadBytes` | 2147483648 | Bytes one `GET /files/download` sends, 2 GiB, a folder counted whole before the first byte |
| `limits.maxUploadBytes` | 536870912 | Bytes one `PUT /files/upload` or `POST /files/fetch` brings, 512 MiB |
| `limits.maxExtractBytes` | 1073741824 | Bytes a zip uploaded with `extract` may unpack to, 1 GiB, counted as they come out |
| `limits.maxExtractFiles` | 20000 | Files a zip uploaded with `extract` may hold |

## Database

WorldAPI keeps the event history, play sessions, the audit log, experience totals, and panel accounts in a database. By default that’s SQLite in `plugins/WorldAPI/worldapi.db` (`world/worldapi/worldapi.db` on a mod server), which needs no setup. A singleplayer world always uses SQLite in its own save, `saves/<world>/worldapi/`, whatever this section says.

To use PostgreSQL, MySQL, or MariaDB:

1. Create the database and the user. WorldAPI creates its tables on start.
2. Point the `database` section at it. The drivers ship in the jar.

   ```yaml
   database:
     type: postgresql
     host: db.example.com
     port: 5432
     name: worldapi
     user: worldapi
     password: "secret"
     properties: { sslmode: require }
   ```

   For MySQL and MariaDB alike, use `type: mysql` and port 3306.

3. Restart the server. `/worldapi reload` keeps the current connection.

Give each server its own database. Switching databases starts the new one empty: nothing is copied over.

Next: [Reverse proxy](Reverse-proxy).
