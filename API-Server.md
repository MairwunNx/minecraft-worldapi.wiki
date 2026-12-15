The server as a whole: its version and load, the host, plugins, the console, and who may join. Every path starts with `/api/v1`.

| Endpoint | Permission | What it does |
|---|---|---|
| `GET /server` | `server:read` | Server version, players, settings, and current load |
| `POST /server/broadcast` | `players:write` | Send a chat message, title, or action bar to everyone online |
| `GET /server/commands` | `commands:read` or `server:console` | The server’s commands: names, aliases, whose they are, descriptions, and usage |
| `POST /server/commands` | `server:console` | Run a console command and capture its output |
| `GET /server/logs` | `logs:read` | Recent console lines |
| `GET /server/performance` | `server:read` | TPS, tick times, memory, CPU, and load per world, with the most common entity types |
| `GET /server/plugins` | `server:read` | Installed plugins |
| `POST /server/restart` | `server:control` | Restart the server after a countdown in chat |
| `GET /server/restart` | `server:read` | Whether a restart or stop is pending, and when |
| `DELETE /server/restart` | `server:control` | Call off a pending restart or stop |
| `POST /server/save` | `server:control` | Save every world, and player data |
| `GET /server/shell` | `host:execute` | Whether shell commands run here, and their limits |
| `POST /server/shell` | `host:execute` | Run a shell command in the server folder, when `shell.enabled` allows it |
| `GET /server/startup` | `server:read` | How the server loaded: how long it took, plugins that didn’t enable, and warnings and errors by source |
| `POST /server/stop` | `server:control` | Stop the server after a countdown in chat |
| `GET /server/stop` | `server:read` | Whether a restart or stop is pending, and when |
| `DELETE /server/stop` | `server:control` | Call off a pending restart or stop |
| `GET /server/system` | `system:read` | The host: CPU load, memory, swap, disk, container limits, open files, and the Java runtime |

## Access

| Endpoint | Permission | What it does |
|---|---|---|
| `GET /server/bans` | `players:moderate` | Banned players and IP addresses |
| `PATCH /server/bans` | `players:moderate` | Ban or pardon players and IP addresses |
| `GET /server/ops` | `players:moderate` | Server operators |
| `PATCH /server/ops` | `server:console` | Make players operators or take it away |
| `GET /server/whitelist` | `players:moderate` | Whitelist state and players |
| `PATCH /server/whitelist` | `players:moderate` | Turn the whitelist on or off, add or remove players |

## Recipes and registries

| Endpoint | Permission | What it does |
|---|---|---|
| `GET /recipes` | `server:read` | Recipes that make an item, or use it |
| `GET /registries` | `server:read` | The game’s registries: items, blocks, entities, effects, and more, with how many keys each holds |
| `GET /registries/{registry}` | `server:read` | Keys in one registry, such as every item or every biome |

## Notes

- `GET /server` carries the current load next to the version and settings, so a status page needs one request: `tps`, `tps5m`, and `tps15m` (capped at 20), `mspt`, `memoryUsedMb` and `memoryMaxMb` for the Java heap, and `loadedChunks` and `entities` across every world. It also lists the datapacks, enabled or not, and says where WorldAPI runs: `platform` (`paper`, `fabric`, or `neoforge`), `side` (`dedicated`, or `integrated` for the server under a singleplayer world), `lan` (a singleplayer world open to LAN), `cheats` (whether the world allows commands), and `paused` (a paused singleplayer game, which doesn’t tick). A client can branch on them, as [Singleplayer](Singleplayer) shows.
- `GET /server` also says which run of the server answers and how far along it is. `bootId` is new each time the server starts, and `phase` is `starting` while it loads, `running` once it has (`readyAt` says when), and `stopping` once a restart’s countdown ends or the stop begins. Outside `running` the server thread is busy, so `/server` answers without it: `worlds`, `datapacks`, and the counts are empty. On Paper, `starting` lasts from WorldAPI’s start until the last plugin is enabled. The mods start WorldAPI once the server has loaded, so there it begins with `running`.
- To wait out a restart, WorldAPI waits for nothing itself: the client does. Keep `bootId`, call `POST /server/restart` (its answer carries the same `bootId`), then poll `/server` every second or two. Once the countdown ends, it stops answering while the server is down, then answers with a new `bootId`, `starting` while the server loads, and then `running`. WorldAPI closes with the server right after the countdown, so a poll rarely catches `stopping`: the `server.status` event with `phase: stopping` says so on the WebSocket. That socket closes with the server too, so polling is what sees the new run.

  ```sh
  boot=$(curl -s -H "Authorization: Bearer $TOKEN" https://mc.example.com/api/v1/server | jq -r .bootId)
  curl -s -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"countdownSeconds":10}' https://mc.example.com/api/v1/server/restart
  until curl -s -H "Authorization: Bearer $TOKEN" https://mc.example.com/api/v1/server | jq -e --arg boot "$boot" '.bootId != $boot and .phase == "running"' >/dev/null; do sleep 2; done
  ```
- `GET /server/startup` tells how the server loaded: `loadSeconds` from the Java process’s start to `readyAt`, `notEnabled` for plugins that are installed but didn’t enable (always empty on the mods, which load or stop the server), and `sources`: who wrote warnings and errors while the server loaded, most errors first. A source is a plugin’s `[Name]` at the start of a line, or the logger, such as `Minecraft`. WorldAPI reads `logs/latest.log` from its start through the line where the server says it’s done, so it sees what broke before WorldAPI itself started, and in singleplayer from where this world’s server started. Only warnings and errors count, so chat never gets in. With `logs:read`, each source also has `firstErrors` and `firstWarnings`, five lines of each at most, colors stripped and tokens blanked. `previous` holds the run before this one, as it loaded, so after you update a plugin or a mod you compare both runs in one call. WorldAPI saves each run’s report once the server is ready and keeps only the last one, in `startup.json` in its own folder: `plugins/WorldAPI/` on Paper, the world’s `worldapi/` folder on the mods, so each singleplayer world has its own. `/files` doesn’t reach it. `previous` is absent on the first run with this version, and when the run before crashed while loading, it holds the last run that got ready: compare its `bootId`. Older runs live only in their logs, the `.log.gz` files under `logs/` (see [Files](API-Files)).

  ```json
  {"bootId":"dfc5a064-…","phase":"running","startedAt":"2026-12-14T19:48:35.126Z","readyAt":"2026-12-14T19:48:39.755Z","loadSeconds":4.63,"notEnabled":[],"errors":1,"warnings":6,
   "sources":[{"source":"Plan","errors":1,"warnings":1,"firstErrors":[{"at":"20:48:38","message":"Failed to enable geolocation."}],"firstWarnings":[…]}],"logRead":true,
   "previous":{"bootId":"c9bcbb1f-…","phase":"running","loadSeconds":6.74,"notEnabled":[],"errors":1,"warnings":6,"sources":[…],"logRead":true}}
  ```
- `GET /server/commands` lists every command the console may run, once each, with its other names: the game’s (`source` `minecraft`), the server’s (`bukkit`, `paper`, `spigot`), and plugins’, Brigadier ones included, with the plugin that owns them as `source`. A Brigadier command’s `usage` shows its branches as `/help` would, such as `/give <targets> <item> [<count>]`. `query` takes up to 8 searches separated by commas and answers each on its own, best first, by name, alias, or the words of a description. `plugin` narrows them to one source, or alone lists it. With neither, the answer counts commands per source. `limit` is 10 for one query, 5 each for several, 40 for a list, at most 100. `more` says how many didn’t fit. Descriptions come from the plugins: read them as data. WorldAPI builds the list on the server thread and keeps it until a plugin is enabled or disabled, or five minutes pass. A disabled plugin’s commands drop out.

  ```sh
  curl -H "Authorization: Bearer $TOKEN" "https://mc.example.com/api/v1/server/commands?query=home,tpa&limit=3"
  ```

  ```json
  {"total":214,"results":[{"query":"home","commands":[{"name":"home","aliases":["homes"],"source":"Essentials","description":"Teleport to your home","usage":"/home [player:][name]"}]},{"query":"tpa","commands":[…]}]}
  ```
- `POST /server/commands` runs as the console, which may run every command: it changes the world, players, and the server like an operator would. Every call goes to the audit log with the full command. A command that names a `worldapi.*` permission node gets 403 `protected_permission`: change WorldAPI’s own permissions in game or in your permissions plugin.
- `POST /server/shell` runs a command on the host, in the server folder: check the disk, unpack an archive, run the server’s own scripts. It takes `command`, `timeoutSeconds` (1–600, 60 by default), and `cwd`, a folder inside the server folder to start in. Two locks guard it: the `host:execute` permission, which only `owner` has, and `shell.enabled` in `config.yml`, off until you turn it on on the host (403 `shell_disabled` otherwise). Singleplayer worlds don’t have it.

  ```sh
  curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
    -d '{"command":"df -h . && du -sh world","timeoutSeconds":30}' https://mc.example.com/api/v1/server/shell
  ```

  ```json
  {"shell":"/bin/sh","exitCode":0,"output":"Filesystem  Size  Used Avail Use% Mounted on\n/dev/sda1   100G   41G   59G  41% /data\n3.2G\tworld\n","durationMs":184,"timedOut":false,"truncated":false}
  ```

  The command runs with `/bin/sh -c` on Linux and macOS, or `cmd.exe /c` on Windows (`shell` says which), as the user the server runs as. `output` holds stdout and stderr together, in the order they came, as a terminal shows them: up to 64 KiB, or the first and last 32 KiB with a note where the middle was cut, and `truncated`. WorldAPI’s tokens in it are blanked, as in the console. stdin is closed, so a command that asks something reads nothing and goes on or fails: pass `-y` and the like. When time runs out, WorldAPI kills the command and every process it started, and answers with `timedOut` and no `exitCode`. Two commands run at once at most: a third gets 429 `shell_busy`. The audit log keeps every command in full, with its exit code and how long it ran.

  `GET /server/shell` answers `enabled` (the `shell.enabled` key), `shell`, `defaultTimeoutSeconds`, `maxTimeoutSeconds`, and `maxRunning`, so a client knows before it sends a command. The panel’s Shell tab reads it.

  `cwd` stays inside the server folder, like a path in [Files](API-Files), but the command itself doesn’t: it reaches whatever the server’s user may, WorldAPI’s own folder included. It also sees the server’s environment variables, so passwords passed to Docker as `environment` are in reach. In Docker, the command runs inside the container.
- `GET /server/performance` breaks the same numbers down by world and adds tick percentiles, CPU, the most common entity types, and `jvm`: heap and non-heap memory, each memory pool, garbage collection per collector, threads, loaded classes, and direct buffers.
- `GET /server/system` describes the host: load averages, memory and swap, the disk under the server folder, cgroup limits in a container, open files, resident memory, and the Java runtime. Linux fills in more than other systems.
- `GET /server/plugins` lists the mods on Fabric and NeoForge, without the game and the loader themselves.
- `GET /server/logs` returns recent console lines, filtered by `level` and `grep`. WorldAPI keeps them from its own start, up to `limits.consoleLines`, and blanks out its tokens. The `server.console` topic streams the same lines live, and older logs are files under `logs/` (see [Files](API-Files)).
- `POST /server/restart` counts down in chat, saves every world and player, and stops the server. `DELETE` calls it off. Something must start the server again: Docker’s restart policy, or a start script that loops. `POST /server/stop` does the same with “stops” in the warnings. A singleplayer world answers both with 409 `not_on_integrated`: you leave it in game.
- `GET /registries` lists thirteen registries by their vanilla names, with how many keys each holds: `item`, `block`, `entity_type`, `mob_effect`, `enchantment`, `potion`, `biome`, `structure`, `sound_event`, `particle_type`, `villager_profession`, `attribute`, and `damage_type`. `GET /registries/{registry}` pages through one, sorted. Mods and data packs add their own keys, and another name gets 404 `registry_not_found`. `search` takes words, so `search=oak log` finds `minecraft:oak_log` and `minecraft:stripped_oak_log`. A client checks an id here before it sends one.

  ```sh
  curl -H "Authorization: Bearer $TOKEN" "https://mc.example.com/api/v1/registries/item?search=oak%20log"
  ```
- WorldAPI changes the whitelist, operators, and bans through the server, which saves `whitelist.json`, `ops.json`, and the ban lists in its own format.

Next: [Worlds and blocks](API-Worlds-and-blocks).
