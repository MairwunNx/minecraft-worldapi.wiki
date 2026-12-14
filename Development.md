How WorldAPI is made and checked.

## Stack

- Kotlin and Gradle Kotlin DSL
- Paper API 26.3, and NeoForm, Fabric Loom, and ModDevGradle for the mods, with Mixin where the loaders have no event
- The expansion API in plain Java, with JUnit
- Ktor with the CIO engine for REST and the WebSocket
- kotlinx-serialization, with kaml for the config
- Exposed and HikariCP for the database
- The Eclipse compiler for Java scripts
- The admin panel: React, Vite, TypeScript, shadcn/ui and Tailwind, TanStack Router and Query, built with Bun

## Tests

`./gradlew build` runs them in every module. There is no MockBukkit for Paper 26.3, so tests that need Bukkit's types use small fakes in `paper/src/test`. The rest live in `core/src/test` and `expansion/src/test`.

The mods have more:

- `ParityTest` in `modcore/src/test` checks that the mods serve the same API as Paper.
- Game tests in `modcore/src/gametest` call WorldAPI over real HTTP on a real server of each loader: worlds by both platforms' names, blocks, players, inventories, entities, events, commands, expansions from another mod, and what anonymous clients may see. `./gradlew build` runs them on Fabric and NeoForge.
- The singleplayer client tests open a game window, enter a world, check that WorldAPI answers on `127.0.0.1`, leave, check that the port is free, and enter a second world with data of its own: `./gradlew :fabric:runClientGameTest :neoforge:runClientGameTest`.

`WORLDAPI_TEST_DATABASES=postgresql://u:p@host:port/db,mysql://...` runs the store tests against real database servers.

## Changing an endpoint

1. Change the route and its data classes.
2. Run `WORLDAPI_UPDATE_OPENAPI=1 ./gradlew test`. It rewrites `docs/openapi.json`. A stale document fails the tests, and so does a mod route that differs from Paper's.
3. In [minecraft-mcp](https://github.com/MairwunNx/minecraft-mcp), run `npm run generate` and fix what the typecheck flags.
4. Describe it on the matching page of this wiki.

Add fields, but don't rename or remove them. Sites, the MCP server, and the exporter read them.

## On a real server

`.claude/scripts/paper_smoke.py` starts a local Paper with the jar and fails on any error about the plugin. With `--check .claude/scripts/worldapi_checks.py`, it also calls the endpoints once the server is up: WorldAPI's `config.yml` gets a token, a free port, and `shell.enabled` before the start, and the checks list, search, write with `dryRun`, upload a file and a zip, move, copy, and delete, download a folder as a zip, run a shell command, and read `phase` and the startup report. `./gradlew :paper:smokeJar` builds a small expansion plugin for it to load next to WorldAPI:

```sh
./gradlew :paper:smokeJar
python3 -I .claude/scripts/paper_smoke.py --game 26.3 --plugin paper/build/libs/worldapi-paper-dev.jar \
  --plugin paper/build/libs/worldapi-smoke.jar --modrinth plan --check .claude/scripts/worldapi_checks.py \
  --expect "Listening on .* endpoints" --expect "Registered extension: WorldAPI" --expect "shares smoke_found: 1 resources" \
  --expect "shares smoke_code: 1 resources, 1 topics, 1 actions" --expect "shares smoke_legacy: 1 resources" --expect "Published ping: true" \
  --ignore 'Plan\] Failed to enable geolocation'
```

`fabric_smoke.py` and `neoforge_smoke.py` do the same for a dedicated Fabric or NeoForge server:

```sh
python3 -I .claude/scripts/fabric_smoke.py --game 26.3 --mod fabric/build/libs/worldapi-fabric-dev.jar --modrinth fabric-api --check .claude/scripts/worldapi_checks.py --expect "Listening on .* endpoints"
python3 -I .claude/scripts/neoforge_smoke.py --game 26.3 --mod neoforge/build/libs/worldapi-neoforge-dev.jar --check .claude/scripts/worldapi_checks.py --expect "Listening on .* endpoints"
```

To call endpoints by hand, run the Docker Compose snippet from [Installation](Installation) with the jar in `plugins/`, and `curl` it with the admin token from its `config.yml`.

## The admin panel

- `cd admin && bun run dev` serves the panel with hot reload and passes `/api` and the WebSocket through to a local server on 8110.
- Its API types come from `docs/openapi.json`: `bun run generate`, which every build runs first, so a changed endpoint fails the panel's typecheck.
- `cd admin && bun run typecheck` checks it alone.

## AI involvement

AI wrote most of the code and the documentation from my task descriptions, and I review what it makes. AI also writes the commit messages from the changes. WorldAPI was built for AI agents to use, so they helped test it too.

Every Monday an autopilot run in GitHub Actions updates the dependencies and the game version with Claude, fixes what breaks, and releases when what the plugin ships changed.

Next: [Releasing](Releasing).
