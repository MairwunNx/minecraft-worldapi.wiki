Worlds and what's in them: rules, the border, blocks, chunks, containers, and entities, and taking back what the API changed. Every path starts with `/api/v1`.

## Worlds

| Endpoint | Permission | What it does |
|---|---|---|
| `GET /worlds` | `server:read` | Every loaded world |
| `GET /worlds/{world}` | `server:read` | Time, weather, moon, border, rules, and load of one world |
| `PATCH /worlds/{world}` | `world:write` | Change time, weather, difficulty, spawn, or PvP |
| `GET /worlds/{world}/border` | `server:read` | World border |
| `PATCH /worlds/{world}/border` | `world:write` | Resize or move the world border |
| `GET /spawn` | `server:read` | Where players join for the first time and respawn without a bed |
| `PATCH /spawn` | `world:write` | Move the spawn point, change its world, or its respawn radius |
| `GET /worlds/{world}/gamerules` | `server:read` | Every game rule with its type, value, and default |
| `PATCH /worlds/{world}/gamerules` | `world:write` | Set game rules |
| `GET /worlds/{world}/locate` | `server:read` (+ `players:private`) | Find the nearest blocks, biomes, or structures |
| `GET /worlds/{world}/stats` | `server:read` | Explored area, region files, and size on disk |

## Blocks and chunks

| Endpoint | Permission | What it does |
|---|---|---|
| `GET /worlds/{world}/biomes/{x}/{y}/{z}` | `server:read` | The biome at a block, with its temperature and humidity |
| `GET /worlds/{world}/blocks` | `server:read` | Every block in a box, as a palette of states and an index for each block, and where monsters could spawn |
| `POST /worlds/{world}/blocks/fill` | `world:write` | Fill a box with one block |
| `GET /worlds/{world}/blocks/{x}/{y}/{z}` | `server:read` (+ `players:private`) | A block: type, state, light, biome, and contents |
| `PUT /worlds/{world}/blocks/{x}/{y}/{z}` | `world:write` | Set one block |
| `GET /worlds/{world}/chunks` | `server:read` | Loaded chunks with entity counts |
| `GET /worlds/{world}/chunks/{chunkX}/{chunkZ}` | `server:read` | One chunk: what lives in it, and how long players stayed |
| `PATCH /worlds/{world}/chunks/{chunkX}/{chunkZ}` | `world:write` | Keep a chunk loaded, or let it go |
| `GET /worlds/{world}/highest/{x}/{z}` | `server:read` | The highest block in a column |

## Containers

| Endpoint | Permission | What it does |
|---|---|---|
| `DELETE /worlds/{world}/blocks/{x}/{y}/{z}/container` | `world:write` | Empty a whole container |
| `POST /worlds/{world}/blocks/{x}/{y}/{z}/container/give` | `world:write` | Add an item to a container |
| `PATCH /worlds/{world}/blocks/{x}/{y}/{z}/container/slots/{slot}` | `world:write` | Put an item in a container slot |
| `DELETE /worlds/{world}/blocks/{x}/{y}/{z}/container/slots/{slot}` | `world:write` | Empty a container slot |
| `POST /worlds/{world}/blocks/{x}/{y}/{z}/container/slots/{slot}/take` | `world:write` | Take some items from a container slot |
| `GET /worlds/{world}/containers` | `server:read` (+ `players:private`) | Chests, barrels, shulker boxes, and other containers near a point |

## Entities

| Endpoint | Permission | What it does |
|---|---|---|
| `GET /worlds/{world}/entities` | `server:read` | Entities in a world, filtered by type, area, name, or chunk |
| `DELETE /worlds/{world}/entities` | `world:write` | Remove many entities by type, optionally around a point |
| `POST /worlds/{world}/entities` | `world:write` | Spawn entities |
| `GET /worlds/{world}/entities/summary` | `server:read` | How many entities there are, of which types, and where they crowd |
| `GET /worlds/{world}/entities/{uuid}` | `server:read` | One entity in detail |
| `PATCH /worlds/{world}/entities/{uuid}` | `world:write` | Change an entity: name, flags, health, position |
| `DELETE /worlds/{world}/entities/{uuid}` | `world:write` | Remove an entity |

## Undo

| Endpoint | Permission | What it does |
|---|---|---|
| `GET /changes` | `world:write` | Changes the API made to blocks and containers, newest first, to undo |
| `POST /changes/{id}/undo` | `world:write` | Take back a change the API made |

## World effects

| Endpoint | Permission | What it does |
|---|---|---|
| `POST /worlds/{world}/explosions` | `world:write` | Make an explosion |
| `POST /worlds/{world}/lightning` | `world:write` | Strike lightning |
| `POST /worlds/{world}/particles` | `world:write` | Show particles at a spot |
| `POST /worlds/{world}/sounds` | `world:write` | Play a sound at a spot |

## Notes

- **Finding things.** `GET /worlds/{world}/locate?kind=block|biome|structure&target=…` finds the nearest of anything. Block search (`target=minecraft:diamond_ore,#minecraft:logs`) reads copies of chunks that are already loaded, off the server thread, and never loads more. It needs a token whatever `auth.anonymous` says, because it would show ores through walls. Biomes and structures ask the world generator, so they reach unexplored land. Structures take prefixes, so `village` finds every kind of village. Visitors locate only when they may see coordinates.
- **The spawn point.** `GET /spawn` names the world players respawn in, the point with `yaw` and `pitch`, `respawnRadius` (that world's `respawn_radius` game rule: players land at a random spot this far around the point), and `spawnProtection` from server.properties. `PATCH /spawn` takes any of `world`, `x`, `y`, `z`, `yaw`, `pitch`, and `respawnRadius`, with the coordinates together. `{"world": "world_nether"}` alone moves the respawn to that world's own point. Every world keeps a point of its own for teleports, which `GET /worlds/{world}` shows as `spawn`. Only the respawn world's point is where players appear.
- **Finding chests.** `GET /worlds/{world}/containers?x=&y=&z=&radius=&item=minecraft:diamond` finds chests, barrels, shulker boxes, hoppers, and the like in loaded chunks, nearest first, with how many of the items each holds, or their five most plentiful items without `item`. A double chest counts once. `GET /blocks/{x}/{y}/{z}` shows one in full.
- **Taking part of a stack.** `POST …/slots/{slot}/take` with `{"amount": n}` takes items and leaves the rest of the stack as it was. It works the same in containers, inventories, and ender chests.
- **What lags.** `GET /worlds/{world}/entities/summary` counts entities per type, dropped items, villagers, named mobs, and pets, and names the ten busiest chunks with their block entities and hoppers, for the whole world or around a point. `GET /worlds/{world}/chunks?sort=entities` and the entity types in `GET /server/performance` add to it.
- **A whole area at once.** `GET /worlds/{world}/blocks?from=x,y,z&to=x,y,z` reads every block in the box, both corners included, up to `limits.maxReadBlocks` (32,768 by default), with y clipped to the world's height. The answer names each block state once in `palette`, most common first, with its count, and `blocks` holds each block's index in it, layer by layer from the bottom: x changes fastest, then z, then y. The block at x, y, z sits at `((y - from.y) * sizeZ + (z - from.z)) * sizeX + (x - from.x)`. `blocks=false` sends the palette alone, for a quick count of what's there.

  ```sh
  curl -H "Authorization: Bearer $TOKEN" "https://mc.example.com/api/v1/worlds/world/blocks?from=100,60,-20&to=115,70,-5&spawns=true"
  ```

  ```json
  {"world":"world","from":{"x":100,"y":60,"z":-20},"to":{"x":115,"y":70,"z":-5},"sizeX":16,"sizeY":11,"sizeZ":16,"palette":[{"state":"minecraft:air","count":1904},{"state":"minecraft:stone","count":612},…],"blocks":[1,1,1,…],"spawnable":[{"x":104,"y":64,"z":-11,"skyLight":0},…],"spawnableTotal":37}
  ```

  `spawns=true` adds where monsters could spawn, as the game decides for a zombie: no block light (in the Nether, any light is fine), a floor with a full top that isn't glass, leaves, ice, magma, or a light source, and room to stand. `spawnable` lists the first 1,000 spots and `spawnableTotal` counts them all. A lit-up base shows its dark corners this way.
- **Undo.** Setting a block, filling a box, and changing a container through the API record what they replaced. `GET /changes` lists those changes, newest first, with who made them (the token, or `panel:<account>`), what they were (`fill minecraft:stone`, `container give`), where, and how many blocks. `world` filters by world. `POST /changes/{id}/undo` puts every block back as it was, a container's items and a sign's text included, and answers how many it `restored` and `skipped`. A block a player or a later change touched since stays as it is now. Send `{"force": true}` to put it back anyway. Players' own actions, blocks that physics moved (sand that fell), and entities aren't part of a change. The journal lives in memory until the server stops, up to `limits.undoBlocks` blocks, and the oldest changes drop out first.
- **Villagers' homes.** `GET /worlds/{world}/entities/{uuid}` shows a villager's `home`, the bed it claimed, and `jobSite`, its workstation, next to its profession and trades. Both are places, so they need `players:private`, or the matching `privacy.anonymous` switch for visitors.
- **Entity lists** page 25 at a time by default and filter by `type`, `name`, `chunk`, or a point and radius.
- **Clearing in bulk.** `DELETE /worlds/{world}/entities?type=minecraft:item` clears entities, around a point if you give one. It never touches players, skips named mobs and tamed pets unless `includeNamed=true`, and `dryRun=true` only counts. `limits.maxEntityRemoval` caps one call.
- **Items** look the same everywhere: containers, inventories, entity equipment, and the `player.inventory` topic. See “Items” on [Players](API-Players).
- **Gear on display.** Visitors see no items that belong to a player unless `privacy.anonymous.inventories` is on: no container contents and no equipment on a player in `GET /entities/{uuid}`. Mobs and armor stands show their gear to everyone, as the game does.

Next: [Players](API-Players).
