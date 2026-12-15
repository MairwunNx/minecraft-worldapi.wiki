The expansion API lets your plugin or mod share its data through WorldAPI, and take requests to act. You declare the parameters, resources, actions, and events you share as fields of one class, the way Exposed declares a table’s columns. WorldAPI serves the resources at `/api/v1/extensions/<id>/…`, streams the events on the [WebSocket](WebSocket), keeps the recorded ones in its history, and the [MCP server](MCP) reads both through its `list_extensions` and `read_extension` tools. Your plugin stays the source of truth: WorldAPI reads a resource when a client asks and stores none of it.

The library is plain Java without dependencies, so it works from Kotlin, Java, or any JVM language, and one expansion runs on Paper, Fabric, and NeoForge. [Extensions](Extensions) shows what clients read.

## 1. Add the library

`com.mairwunnx:worldapi-expansion` is on Maven Central. Add it as `compileOnly`: WorldAPI’s jar carries the same classes, so yours never should.

```kotlin
// build.gradle.kts
repositories { mavenCentral() }
dependencies { compileOnly("com.mairwunnx:worldapi-expansion:2.1.0") }
```

```xml
<!-- pom.xml -->
<dependency>
  <groupId>com.mairwunnx</groupId>
  <artifactId>worldapi-expansion</artifactId>
  <version>2.1.0</version>
  <scope>provided</scope>
</dependency>
```

The API has its own version, apart from WorldAPI’s. Within a major version it only grows. WorldAPI 4.5.0 brings 2.0, the API this page describes, in the package `com.mairwunnx.worldapi.expansion.v2`, and WorldAPI 4.6.0 brings 2.1 with [actions](#actions).

## 2. See WorldAPI’s classes

Your plugin needs WorldAPI’s copy of the classes. In `plugin.yml`, list it in `softdepend` (or `depend`, if your plugin can’t run without it):

```yaml
softdepend: [WorldAPI]
```

A Paper plugin joins its class path in `paper-plugin.yml`:

```yaml
dependencies:
  server:
    WorldAPI:
      load: BEFORE
      required: false
      join-classpath: true
```

## 3. Declare the data

Events and typed answers are records: a `@JvmRecord data class` in Kotlin, a `record` in Java. Their components become the JSON clients get and the schema `GET /extensions` shows.

**Kotlin**

```kotlin
package com.example.bosses

import com.mairwunnx.worldapi.expansion.v2.Place
import com.mairwunnx.worldapi.expansion.v2.PlayerRef

@JvmRecord data class Hunter(val player: PlayerRef, val level: Int, val kills: Int)
@JvmRecord data class BossKilled(val killer: PlayerRef, val type: String, val level: Int, val place: Place)
@JvmRecord data class BossSpawned(val type: String, val place: Place)
```

**Java**

```java
public record Hunter(PlayerRef player, int level, int kills) {}
public record BossKilled(PlayerRef killer, String type, int level, Place place) {}
public record BossSpawned(String type, Place place) {}
```

## 4. Write the expansion

**Kotlin**: an `object`, so every part of your plugin reaches its events.

```kotlin
package com.example.bosses

import com.mairwunnx.worldapi.expansion.v2.Expansion
import java.util.NoSuchElementException

object BossesExpansion : Expansion("bosses", "Bosses", "Bosses and their hunters") {
    val limit = integer("limit", "How many hunters", 1, 50, 10)
    val player = player("player", "A player’s name or UUID")

    val hunters = resource("hunters", "The best hunters") { req -> Bosses.top(req[limit]) }.query(limit).returnsListOf(Hunter::class.java).publicly()
    val card = resource("players/{player}", "A player’s level and kills") { req -> Bosses.card(req[player]) ?: throw NoSuchElementException("${req[player].name} hunts no bosses") }.returns(Hunter::class.java).publicly()
    val alive = resource("bosses", "The bosses alive, where they are") { Bosses.alive() }.onServerThread()

    val killed = event("boss.killed", BossKilled::class.java, "Players killed a boss").publicly().recorded()
    val spawned = event("boss.spawned", BossSpawned::class.java, "A boss appeared")
}
```

**Java**: a class with one instance.

```java
package com.example.bosses;

import com.mairwunnx.worldapi.expansion.v2.Event;
import com.mairwunnx.worldapi.expansion.v2.Expansion;
import com.mairwunnx.worldapi.expansion.v2.Param;
import com.mairwunnx.worldapi.expansion.v2.PlayerRef;
import com.mairwunnx.worldapi.expansion.v2.Resource;

public final class BossesExpansion extends Expansion {
    public static final BossesExpansion INSTANCE = new BossesExpansion();

    public final Param<Integer> limit = integer("limit", "How many hunters", 1, 50, 10);
    public final Param<PlayerRef> player = player("player", "A player’s name or UUID");

    public final Resource hunters = resource("hunters", "The best hunters", req -> Bosses.top(req.get(limit))).query(limit).returnsListOf(Hunter.class).publicly();
    public final Resource card = resource("players/{player}", "A player’s level and kills", req -> Bosses.card(req.get(player))).returns(Hunter.class).publicly();
    public final Resource alive = resource("bosses", "The bosses alive, where they are", req -> Bosses.alive()).onServerThread();

    public final Event<BossKilled> killed = event("boss.killed", BossKilled.class, "Players killed a boss").publicly().recorded();
    public final Event<BossSpawned> spawned = event("boss.spawned", BossSpawned.class, "A boss appeared");

    private BossesExpansion() {
        super("bosses", "Bosses", "Bosses and their hunters");
    }
}
```

Declare a parameter above the resource whose path names it. Everything is fixed once the expansion registers: a declaration after that throws.

## 5. Register it

Either register in code, only when WorldAPI is there:

```kotlin
override fun onEnable() {
    if (server.pluginManager.getPlugin("WorldAPI") != null) BossesExpansion.register()
}
```

```java
@Override
public void onEnable() {
    if (getServer().getPluginManager().getPlugin("WorldAPI") != null) BossesExpansion.INSTANCE.register();
}
```

Or let WorldAPI find it: put your class’s full name in `src/main/resources/META-INF/services/com.mairwunnx.worldapi.expansion.v2.Expansion`. WorldAPI takes a Kotlin `object` through its `INSTANCE`, and a Java class through its `INSTANCE` field or a public constructor without arguments, when your plugin is enabled. Nothing in your code then mentions WorldAPI.

Either way WorldAPI drops your expansion when your plugin stops, and `unregister()` does it earlier. The log says what it took:

```
[WorldAPI] Bosses shares bosses: 3 resources, 2 topics
```

## 6. Publish events

```kotlin
BossesExpansion.killed.publish(BossKilled(PlayerRef(player.uniqueId, player.name), "zombie", 40, Place(player.world.name, player.x, player.y, player.z)))
```

```java
BossesExpansion.INSTANCE.killed.publish(new BossKilled(new PlayerRef(player.getUniqueId(), player.getName()), "zombie", 40, new Place(player.getWorld().getName(), player.getX(), player.getY(), player.getZ())));
```

An event goes out only through the field that declared it, and only with its own record, so the compiler catches a wrong name or wrong data. `publish` is safe from any thread, and the event reaches clients from the server thread. It returns `false`, and drops the event, while WorldAPI isn’t running, so you can call it without checking.

## Parameters

| Declaration | Reads | When it’s missing |
|---|---|---|
| `integer(name, description, min, max, fallback)` | A whole number, kept between `min` and `max` | `fallback` |
| `text(name, description)` | Any text | null |
| `flag(name, description)` | `?name`, `true`, `1`, or `yes`; `false`, `0`, or `no` | false |
| `choice(name, description, Sort::class.java, Sort.KILLS)` | One of an enum’s constants by name, in any case | the fallback you give |
| `player(name, description)` | A player by name or UUID, online or not | null |

- A path takes a parameter by name, like `{player}`. A query takes it through `query(...)` on the resource.
- Read it with `req[limit]` in Kotlin or `req.get(limit)` in Java. WorldAPI checks every query parameter before your handler runs, so a bad value answers 400 even when you skip it, and a player nobody knows answers 404.
- `GET /extensions` lists each resource’s parameters with their kinds, bounds, and choices, so descriptions stay plain text.
- A parameter is declared once, and every resource and action that lists it shares its declaration. One that needs it otherwise says so on itself, since API 2.1: `.query(limit).orElse(limit, 3).between(limit, 1, 10)` for a smaller board, `.required(type)` for one that can’t do without it.

## Resources

- A path is segments of `a-z 0-9 _ -`, or `{name}` for a declared parameter.
- A handler returns records or plain Java values: maps, lists, arrays, strings, numbers, booleans, and null. UUIDs, enums, and times turn into strings, anything else into its `toString()`. A `CompletionStage` of those lets you finish on your own thread. WorldAPI waits up to 10 seconds.
- `returns(Hunter::class.java)` and `returnsListOf(Hunter::class.java)` name the record you answer with, for the schema.
- `req.anonymous()`, `req.can(Permission.PLAYERS_PRIVATE)`, and `req.seesCoordinates()` say who asks, so one resource can show more to some clients. [Tokens and permissions](Tokens-and-permissions) lists the permissions.
- Throw `IllegalArgumentException` for 400 and `NoSuchElementException` for 404, each with a short message for the client. Any other exception answers 502.
- Handlers run on a worker thread unless the resource calls `onServerThread()`. There, keep them quick and never wait on the network or a database: return a `CompletionStage` instead.

## Events

Each event becomes the topic `ext.<id>.<name>`, like `ext.bosses.boss.killed`. `recorded()` keeps the events in `GET /events`, and `publicly()` lets visitors subscribe. The first `PlayerRef` among the record’s components is the event’s player, and the first `Place` names its world, so `GET /events?player=Steve` finds it.

## Actions

An action lets a client ask your plugin to do something: spawn one of its bosses, put a player into AFK. Clients call it with `POST` or `DELETE /extensions/<id>/<path>`, and the MCP server with `call_extension`. Actions need API 2.1 and WorldAPI 4.6.0.

```kotlin
object BossesExpansion : Expansion("bosses", "Bosses", "Bosses and their hunters") {
    val type = text("type", "A boss type, like zombie").required()
    val level = integer("level", "The boss level", 1, 100, 10)
    val at = place("at", "Where to spawn it").required()
    val player = player("player", "A player’s name or UUID")

    val spawn = action("bosses/spawn", "Spawns a boss", ::spawn).body(type, level, at).permission(Permission.WORLD_WRITE).returns(Spawned::class.java).onServerThread()
    val forgive = remove("players/{player}/streak", "Forgets a player’s deaths in a row", ::forgive).permission(Permission.PLAYERS_MODERATE).onServerThread()

    private fun spawn(req: Request): Spawned = Bosses.spawn(req[type], req[level], req[at])
    private fun forgive(req: Request) = Bosses.forgive(req[player].uuid())
}
```

```java
public final Action spawn = action("bosses/spawn", "Spawns a boss", this::spawn).body(type, level, at).permission(Permission.WORLD_WRITE).returns(Spawned.class).onServerThread();
```

- `action(...)` is a `POST` with a JSON body, `remove(...)` a `DELETE`. `body(...)` names the body’s fields, `query(...)` the query’s, and the path’s `{parameters}` come as for a resource.
- `place(name, description)` reads a `Place` from the body, sent as `{"world": "world", "x": 0, "y": 64, "z": 0}`. `required()` on any parameter makes a request without it answer 400.
- **Every action names a `permission(...)`**: `WORLD_WRITE` for one that changes the world, `PLAYERS_MODERATE` for one that acts on another player, and so on. WorldAPI refuses an expansion with an action that names none.
- An action never answers a visitor without a token, whatever the server’s anonymous settings. WorldAPI records every call in its audit log, with the token’s name, the path, and the answer’s status.
- Answers and exceptions work as for resources: 400 for `IllegalArgumentException`, 404 for `NoSuchElementException`, 502 for anything else.
- An expansion built against 2.1 that also runs on WorldAPI 4.5.0 should declare its actions in an expansion of their own, so the older WorldAPI keeps its resources when `action` is missing.

## Privacy

WorldAPI looks at the types in your records, so you rarely check anything yourself:

- **A `Place` never reaches a client that mustn’t see coordinates**, in events and in answers alike, unless the server’s owner opened coordinates to visitors. Keep coordinates in `Place`. For anything else, check `req.seesCoordinates()`.
- **A `PlayerRef` hides the event while that player is vanished**, wherever it sits in the record, for every client without `players:moderate`.
- A resource or a topic needs a token unless it’s `publicly()`. Even then, the server’s owner can hide your namespace, one resource (`bosses/bosses`), or one topic in `extensions.private` in WorldAPI’s [configuration](Configuration). Never make public what a visitor shouldn’t see: inventories, addresses, or chat.

## Rules WorldAPI checks

While the expansion is built, the library throws for:

- an id that isn’t 1 to 32 of `a-z 0-9 _ -`
- an event, a resource, or a parameter declared twice
- a path that names a parameter you didn’t declare above it

When it registers, WorldAPI refuses an id another plugin owns, an action without a permission, and an expansion built against a newer API than its own. Each refusal is a line in WorldAPI’s log, and your plugin keeps running.

## Fabric and NeoForge

The API doesn’t depend on Bukkit, Fabric, or NeoForge, so one expansion serves every platform. WorldAPI’s mods find expansions the same way, through `META-INF/services` in any mod’s jar or `register()`. Depend on `com.mairwunnx:worldapi-expansion` with `compileOnly` (Loom’s `modCompileOnly` isn’t needed: it’s plain Java), and add WorldAPI to your mod’s optional dependencies so it loads first. In singleplayer, WorldAPI starts with each world you open and stops when you leave. A registered expansion stays registered in between and reaches every next world. `publish` returns `false` while no world is open, and `Expansion.available()` says whether one is.

## API 1

Plugins built against API 1 (`com.mairwunnx.worldapi.expansion`, `WorldApiExpansion` with `requiresApi()`) keep running on every WorldAPI with API 1 or 2. Its classes are deprecated: move to API 2 when you next touch the expansion. Clients see the same namespace, paths, and topics as long as you keep the id, the paths, and the event names.

Next: [Java scripts](Java-scripts).
