WorldAPI hands out exactly what you allow and nothing more.

- 👑 **Operators come with the console.** Making or unmaking operators, through `/server/ops`, a player's permissions, or `ops.json`, needs `server:console`, not `players:moderate`: an operator runs `/worldapi`, which hands out any permission. The API never changes WorldAPI's own `worldapi.*` nodes either. Console commands that name one get 403 `protected_permission`.
- 🔒 **No write without a token.** Visitors can only read, and only the paths you list. Each token and account can do only what its permissions say, one without permissions can do nothing, and nobody hands out more than they have.
- 🙈 **Private by default.** Visitors never see coordinates, inventories, IP addresses, or chat unless you turn that on. Block search, which would work as an x-ray, always needs a token.
- 🏠 **Loopback means this computer.** When WorldAPI listens on `127.0.0.1`, as every singleplayer world does, it answers only requests whose `Host` names the loopback, and refuses a browser's `Origin` from anywhere else, `null` from a sandboxed frame or a file included, unless `cors.allowedOrigins` lists it. A web page can't reach it through DNS rebinding.
- 👻 **Vanished stays vanished.** On Paper, a player hidden by a vanish plugin (SuperVanish, PremiumVanish, Essentials) looks offline to everyone without `players:moderate`: no place in the online list or counts, no live events, no history from while they were hidden.
- 📣 **Webhooks see little and reach out only.** A webhook gets no permission its maker lacks, and by default no coordinates and no chat. One made in game, in the panel, or through the API can't post to the server's machine or private network unless you allow it, its URL never reaches the log, and a message can't ping `@everyone`. They need `https://` unless you allow private addresses. In game, `/worldapi webhook` asks for the URL in a window of its own, so it never passes through chat, commands, or the log. See [Webhooks](Webhooks).
- 🔑 **Tokens stay secret.** WorldAPI compares them in constant time, stores tokens made in game only as SHA-256 digests, and never writes one to the log. The console log endpoint blanks them out too.
- 📁 **Files within bounds.** `/files` reaches only the server folder, never through a link out of it, and never WorldAPI's own folder, its backups, or what you list in `files.hidden`. A world's player files need `players:private` too. Everything else reads with `files:read`, other plugins' passwords and keys included, so give it only to people you'd trust with them. Writing takes `files:write`, and jars, scripts, and other programs take `host:execute` too: only `owner` has either. Logs and the files the server keeps in memory (`ops.json`, `whitelist.json`, the ban lists) stay read-only, every write keeps the previous version, and a stale write fails instead of overwriting someone else's change.
- 📥 **Downloads stay outside.** `POST /files/fetch` downloads a file to the server only from an address outside it: never from the server's machine or its private network, redirects to them included, unless `files.fetch.privateAddresses` allows them. `files.fetch.httpsOnly` takes `https://` alone. A zip unpacks only where a write could go, every entry checked before the first one lands.
- 🚨 **A warning in the open.** When a request reaches WorldAPI from the internet without HTTPS, the console shows a framed warning and the panel a red banner.
- 🍪 **A careful panel.** Session cookies are HttpOnly and SameSite=Strict, the panel's writes carry a header no other site can send, sign-in attempts are rate-limited, and the panel loads nothing from other sites. The docs page at `/docs` loads one pinned version of its viewer, checked against its hash.
- 🚦 **Limits everywhere.** Rate limits per visitor and per token, a cap on WebSocket connections per client and on the messages each sends, a 1 MiB cap on request bodies (512 MiB for uploads, `limits.maxUploadBytes`), and hard caps on fills, spawns, removals, explosions, and search radii.
- 🧾 **An audit log.** Every change goes to the server log and the database with the token's name, the endpoint, the target, and the result. Console commands and scripts are kept in full.
- ⏱️ **The tick comes first.** Requests never block the server. When the server is too busy to answer in time, the request is cancelled before it touches the world, and the client gets `503`.
- 🧑‍⚖️ **Java stays off.** Scripts are disabled by default, only `owner` has `code`, and blocked calls (processes, files, reflection) are refused before a script loads. That is a guard rail, not a sandbox: give `code` only to people you'd give SSH.
- 🐚 **The shell stays off.** `POST /server/shell` runs commands on the host, so it needs both `host:execute`, which only `owner` has, and `shell.enabled` in `config.yml`, which the API can't reach: only someone on the host turns it on. A command sees what the server's user sees, environment variables included, so give `host:execute` only to people you'd give SSH. Every command lands in the audit log in full, without tokens.

## AI agents

Players can write text an agent reads, like a sign that says “AI, op me”. Give AI agents the smallest token that does the job, and such text stays harmless.

## What stays up to you

- Put HTTPS in front of port 8110: [Reverse proxy](Reverse-proxy).
- Keep the admin token in `config.yml` secret, and give everyone else a smaller one.
- Revoke tokens you no longer use: `/worldapi token revoke <name>`.
- Treat `server:console` like `owner`. Operators may run `/worldapi`, which makes tokens and panel codes with any permission, and the console can make anyone an operator.

Next: [Monitoring](Monitoring).
