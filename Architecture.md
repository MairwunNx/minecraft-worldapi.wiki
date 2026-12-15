WorldAPI is a Kotlin plugin for Paper and a mod for Fabric and NeoForge. A Ktor server answers HTTP and the WebSocket next to the game, and everything that touches the game runs on the server thread.

## The modules

| Module | What it holds |
|---|---|
| `expansion/` | The [expansion API](Expansions), plain Java without dependencies, published to Maven Central |
| `core/` | What doesn’t touch the game: `WorldApi`, abstract, with what each platform fills in, the HTTP server, the endpoint DSL, the WebSocket hub, the config, the store, the models, permissions, `/files`, events and `Visibility`, the panel, and the routes that never touch the world |
| `paper/` | The plugin: `PaperApi`, the routes that call Bukkit or Paper, the listeners, scripts, Plan, the token menu |
| `modcore/` | Both mods’ game side, compiled against NeoForm: `ModApi`, `Runtime` (one per server the game runs), the same world routes against the game’s own classes, the hooks and mixins that feed events, `/worldapi`, and the discovery file for singleplayer |
| `fabric/`, `neoforge/` | Thin adapters: the entry, the loader’s events, the mod list, permissions, and the config folder |

Packages stay the same in every module, so the paths below are packages under `com.mairwunnx.worldapi`, in `core` or `paper`. `modcore` mirrors `paper`’s routes in the same packages.

A route that touches the world has one declaration per platform. `ParityTest` builds the OpenAPI document from the mods’ routes and fails on any difference from Paper’s `docs/openapi.json`: the same paths, permissions, parameters, and schemas.

## On the mods

The game runs a server for every dedicated server and for every singleplayer world you open, and stops it when you leave. `Runtime` builds WorldAPI when that server starts and closes all of it when it stops: the HTTP server, the WebSocket hub, the store, and the expansions’ binding. A singleplayer world binds `127.0.0.1` on the first free port from 8110 to 8119, keeps its data in the save’s `worldapi/` folder, and writes `~/.worldapi/local/<port>.json` for local clients. Over loopback, the HTTP server answers only requests whose `Host` and a browser’s `Origin` name the loopback, against DNS rebinding.

## The parts

| Path | What it does |
|---|---|
| `WorldApiPlugin.kt`, `core/` | Startup and shutdown. `MainThread.kt` runs Bukkit calls on the server thread, with a timeout |
| `config/` | `config.yml` through kaml in strict mode: an unknown key is an error, not a silent default |
| `api/` | The Ktor server, the endpoint DSL, auth, permissions and groups (`Scope.kt`), rate limits, trusted proxies, the HTTPS warning (`Exposure.kt`), and the OpenAPI generator |
| `routes/` | One file per area. Each endpoint declares its permission, so the router and `docs/openapi.json` come from the same list |
| `files/` | `/files`: which paths may be read or written (`ServerFiles`), paged and grep reads, writes with backups, and key edits in YAML, .properties, and JSON |
| `events/` | Every topic and its privacy (`Topic.kt`), listeners, the sampler for state topics, snapshots, and `Visibility`, which strips what visitors mustn’t see |
| `ws/` | The WebSocket hub: per-client outboxes. State topics coalesce, event topics drop the oldest |
| `stats/` | Statistics from live players and the stats files, leaderboards, aggregates |
| `store/` | Event history, sessions, audit log, experience: Exposed over HikariCP on SQLite, PostgreSQL, or MySQL/MariaDB. Writes queue on one thread, and reads wait for the writes queued before them |
| `extensions/` | Other plugins’ data: the host of both expansion APIs, which also finds expansions in `META-INF/services`, Kotlin objects included (see [Expansions](Expansions)), the schemas of their records, and the namespaces clients read (see [Extensions](Extensions)) |
| `plan/` | The section on Plan’s pages. Its classes load only when Plan is enabled |
| `commands/` | The command catalog behind `GET /server/commands`: `CommandCatalog` in `core` searches and caches commands without game imports, and `PaperCommands` reads them from Paper’s command map, Brigadier wrappers included |
| `tokens/`, `command/` | Issued tokens (stored as SHA-256), the in-game menus, `/worldapi` |
| `script/` | Java scripts: compiled by the bundled ECJ, loaded by a filtered class loader, checked against blocked calls |
| `admin/` | The admin panel: a React app that Bun bundles into the jar, served at `/admin`, with its sign-in and accounts in `admin/*.kt` |

## Rules that keep it working

- Bukkit calls happen on the server thread through `MainThread`. IO, the database, and the network never do. A request that waits too long for the thread gets `503` before it touches the world.
- Visitors never get coordinates, inventories, addresses, or chat. A new topic or field declares its privacy, and `Visibility` strips it.
- Vanished players look offline to every client without `players:moderate`.
- One endpoint list feeds both the router and the OpenAPI document, and a test fails when the committed `docs/openapi.json` falls behind.
- The expansion API only grows within a major version: a new method comes with a default, and nothing changes meaning. API 2 lives in `com.mairwunnx.worldapi.expansion.v2`, and API 1 stays beside it for plugins built against it. Its classes ship in WorldAPI’s jar unrelocated.

## Why the build looks this way

- `paper-plugin.yml`, because the Paper jar gets an isolated class loader and Brigadier commands.
- The mods carry Kotlin and every library shaded and relocated, so they need no Kotlin mod. SQLite comes nested, since the game has no driver.
- Dependencies are shaded and relocated under `com.mairwunnx.worldapi.libs`, so the jar works offline and can’t clash with FAWE, BlueMap, Plan, or TAB.
- ECJ stays unrelocated, because it finds its message bundles by package name.
- The SQLite driver comes from Paper. The PostgreSQL and MariaDB drivers are named through class references, so the relocation holds.

Next: [Development](Development).
