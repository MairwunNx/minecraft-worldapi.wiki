WorldAPI runs on Minecraft 26.3 with Java 25: as a plugin for Paper or a fork of it, like Purpur, and as a mod for Fabric (with [Fabric API](https://modrinth.com/mod/fabric-api)) or NeoForge. Each platform has its own jar: `worldapi-paper.jar`, `worldapi-fabric.jar`, `worldapi-neoforge.jar`. [Plan](https://modrinth.com/plugin/plan) is optional, on Paper. For the world you play alone, see [Singleplayer](Singleplayer).

## With Docker (recommended)

If your server runs in [itzg/minecraft-server](https://docker-minecraft-server.readthedocs.io), it fetches WorldAPI itself.

1. Name WorldAPI in `MODRINTH_PROJECTS`:

   ```yaml
   services:
     minecraft:
       image: itzg/minecraft-server:java25
       environment:
         EULA: "TRUE"
         TYPE: PAPER
         VERSION: "26.3"
         MODRINTH_PROJECTS: |
           worldapi
       ports: ["25565:25565"]
       volumes: ["./data:/data"]
   ```

2. Start it: `docker compose up -d`.

`worldapi:<version>`, like `worldapi:4.2.0`, pins a version. To take the jar from GitHub instead, use `PLUGINS: https://github.com/MairwunNx/minecraft-worldapi/releases/latest/download/worldapi-paper.jar`.

For a Fabric server, set `TYPE: FABRIC` and `MODRINTH_PROJECTS: fabric-api,worldapi`; for NeoForge, `TYPE: NEOFORGE` and `MODRINTH_PROJECTS: worldapi`. The image picks the version for the loader.

Port 8110 stays inside Docker on purpose. [Reverse proxy](Reverse-proxy) shows how to publish it safely.

## By hand

1. Download the jar for your platform from [Modrinth](https://modrinth.com/plugin/worldapi), [Hangar](https://hangar.papermc.io/MairwunNx/WorldAPI) (Paper only), or GitHub: [Paper](https://github.com/MairwunNx/minecraft-worldapi/releases/latest/download/worldapi-paper.jar), [Fabric](https://github.com/MairwunNx/minecraft-worldapi/releases/latest/download/worldapi-fabric.jar), [NeoForge](https://github.com/MairwunNx/minecraft-worldapi/releases/latest/download/worldapi-neoforge.jar). `worldapi.jar` is the Paper one, for older links.
2. Put it in `plugins/` on Paper, or in `mods/` on Fabric and NeoForge.
3. Restart the server.

## What happens on the first start

WorldAPI writes `plugins/WorldAPI/config.yml` (`config/worldapi/config.yml` on the mods) with a fresh admin token and listens on port 8110. The console says so: `Listening on 0.0.0.0:8110/api/v1 with … endpoints`.

## On Fabric and NeoForge

A dedicated mod server serves the same API as Paper, with a few differences:

- Worlds are named by dimension: `overworld`, `the_nether`, `the_end`, and a mod's own as `namespace:path`. Paper's names (`world`, `world_nether`, `world_the_end`) work too, and Paper takes these.
- WorldAPI's data lives in `world/worldapi/`, its config in `config/worldapi/`.
- `GET /server/plugins` lists the mods. `/worldapi` needs operator level 2, or `worldapi.admin` from fabric-permissions-api (LuckPerms, for one) or NeoForge's PermissionAPI.
- [Java scripts](Java-scripts) run on Paper only.

Next: [First steps](First-steps).
