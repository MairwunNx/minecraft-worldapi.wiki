Other plugins share their data through WorldAPI: resources clients read and events they subscribe to, each plugin under a namespace of its own, like `mobosses` for Mo’Bosses. The plugin stays the source of truth. WorldAPI reads a resource when a client asks and keeps none of it. It records only the events the plugin marks `recorded`, in the event history like its own.

This page is for clients. To share your own plugin's data, use the [expansion API](Expansions), a small library on Maven Central for Kotlin and Java.

## Reading it as a client

| Endpoint | Permission | What it does |
|---|---|---|
| `GET /extensions` | `server:read` | Other plugins’ data: their namespaces, resources, and event topics |
| `GET /extensions/{namespace}/{path}` | `server:read` | One resource of a plugin, read from the plugin as it is now |
| `POST /extensions/{namespace}/{path}` | the action's own | Does something through a plugin, as the plugin's action says |
| `DELETE /extensions/{namespace}/{path}` | the action's own | Takes something away or ends it through a plugin, as the plugin's action says |

- `GET /extensions` lists the namespaces, with their resources and topics, that the client may see. For a plugin on API 2 of the expansion API, each resource lists its `params` (name, `in` the path or the query, kind, bounds, fallback, and choices) and `returns`, the shape of its answer, and each topic its `data`, all as JSON Schema where it's a shape.
- `GET /extensions/{namespace}/{path...}` reads one resource, like `/extensions/mobosses/players/Steve`, straight from the plugin. Query parameters pass through to it. A value that doesn't fit a declared parameter answers 400, and an unknown player 404.
- A plugin's places, in answers and events alike, reach only clients that may see coordinates.
- `POST` and `DELETE` call a plugin's actions, since WorldAPI 4.6.0. `GET /extensions` lists them for clients with a token: the method, the path, the permission each needs, and the parameters it reads from the path, the query, and the JSON body, with a place as `{"world": "world", "x": 0, "y": 64, "z": 0}`. An action never answers a visitor without a token, and every call lands in the audit log. The [MCP server](MCP) calls them with `call_extension`.
- A plugin answers 400 for a bad request and 404 for something that isn't there. When it fails or takes longer than 10 seconds, WorldAPI answers 502.
- The [MCP server](MCP) reads the same through its `list_extensions` and `read_extension` tools.

## Events

Each becomes the topic `ext.<namespace>.<event>`, like `ext.mobosses.boss.killed`. Subscribe to it on the [WebSocket](WebSocket) like any topic, and `GET /events?type=ext.mobosses.boss.killed` returns the recorded ones. Their data loses `location`, `position`, the other coordinate keys, and every place the plugin declared for visitors unless `privacy.anonymous.coordinates` is on, as with WorldAPI's own topics. An event that names a vanished player, anywhere in its data, reaches only clients with `players:moderate`.

## Privacy

Everything a plugin shares needs a token, unless the plugin marks it public. Then visitors may read it too, unless the server's `extensions.private` lists its namespace (`mobosses`), its resource (`mobosses/bosses`), or its topic (`ext.mobosses.boss.spawned`). Visitors reach these through `/extensions` and `/extensions/**` in `auth.anonymous.endpoints`, which the default config has. `extensions.enabled: false` turns them all off.

## The bridge is gone

Up to 3.4, plugins could also register through a `java.util.function.Function` WorldAPI put in Bukkit's `ServicesManager`. WorldAPI 4.0.0 removed it: a plugin that still uses it finds nothing there and shares nothing. Move it to the [expansion API](Expansions): clients see the same namespace, paths, and events, as they did when Mo’Bosses 2.9 moved.

Next: [Expansions](Expansions).
