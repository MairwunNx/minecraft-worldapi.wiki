`/files` reaches the whole server folder: `server.properties`, Paper’s `config/`, every plugin’s folder and jar, the worlds, and `logs/`. Paths are relative, with forward slashes. Every path below starts with `/api/v1`.

| Endpoint | Permission | What it does |
|---|---|---|
| `GET /files` | `files:read` | List a folder of the server |
| `GET /files/download` | `files:read` | Download a file as it is, or folders and several files as a zip |
| `POST /files/edit` | `files:write` | Replace exact text in a file |
| `GET /files/read` | `files:read` | Read a text file in pages of numbered lines, or grep it |
| `POST /files/operations` | `files:write` | Move, rename, copy, or delete files and folders, and make folders |
| `POST /files/fetch` | `files:write` | Download a file from the internet into the server folder |
| `GET /files/search` | `files:read` | Find files by name or text across the server folder |
| `POST /files/set` | `files:write` | Set values in a YAML, .properties, or JSON config by dotted path |
| `PUT /files/write` | `files:write` | Create a file or replace it whole |
| `PUT /files/upload` | `files:write` | Upload a file as it is, or a zip to unpack into a folder |
| `GET /server/configs` | `files:read` | Where the server’s and each plugin’s configs are |

`GET /files`, `GET /files/read`, `GET /files/search`, and `GET /files/download` also take `logs:read` instead of `files:read`, for files under `logs/`. A world’s player files need `players:private` on top (see “Player files”).

## Reading

1. `GET /server/configs` lists the configs that exist here.
2. `GET /files?path=plugins/TAB` lists a folder, or a tree of it (see “Listing”).
3. `GET /files/read?path=…` returns numbered lines as an editor shows them, `<number>\t<text>`:
   - 200 at a time from `offset`, and `nextOffset` reads on.
   - or the last `tail` lines.
   - or, with `grep` (text, or a regular expression with `regex=true`), the matching lines with `context` lines around each, `--` between groups.

`totalLines` and `matches` count the whole file. A grep that runs past 5 seconds stops with 400 `grep_timeout`: pick a simpler pattern. Lines past 2000 characters are cut, an answer stops at `limits.maxReadChars`, and gzipped logs (`.log.gz`) read as text.

## Searching

`GET /files/search` finds a file without guessing its path: by name like Glob, or by text like Grep, over a whole folder in one call.

| Parameter | What it does |
|---|---|
| `path` | The folder or file to search, or the server folder when absent |
| `name` | A glob relative to `path`, as `pattern` in “Listing”: `server.properties`, `*.yml`, `plugins/*/config.yml` |
| `grep` | Text to find in any letter case, or with `regex=true` a regular expression |
| `context` | Lines around each match, 0–5 |
| `limit` | Matching lines, 1–1000, 100 by default. Without `grep` or with `filesOnly`, files |
| `filesOnly` | With `grep`: only the files and their number of matches, as `rg -c` |

Without `grep`, you get the files whose path matches `name`, with their `size` and `modified`, in order by path. With `grep`, each file with a match comes with its lines:

```json
{ "path": "", "scanned": 195, "skipped": 171,
  "files": [{ "path": "server.properties", "size": 1751, "modified": "2026-12-14T17:18:02Z", "matches": 1,
              "lines": [{ "line": 65, "text": "spawn-protection=0", "match": true }] }] }
```

`line` is the number `/files/read` takes as `offset`, so `GET /files/read?path=server.properties&offset=65` starts there. Context lines say `"match": false`, and a line longer than 500 characters is cut around its match, with `…` where text was left out.

A grep reads text files only. Binaries, files over `limits.searchFileBytes` (8 MiB), and gzipped logs count as `skipped`: a `.gz` file reads when `path` is that file or `name` mentions `gz`, as in `path=logs&name=*.gz&grep=error`. Links to folders aren’t followed.

One search looks at `limits.searchFiles` files (20,000), reads `limits.searchBytes` bytes (256 MiB), and runs for 10 seconds at most. When one runs out, or `limit` matches are found, the answer holds what was found so far, `truncated` says what stopped it (`files`, `bytes`, `time`, or `limit`), and `hint` suggests the next step: narrow `path` or `name`. A regular expression that spends more than 5 seconds on one file answers 400 `grep_timeout`.

Each client finds only what it could read: `logs/` with `logs:read`, the rest with `files:read`, and nothing WorldAPI never shares, not even by name.

## Listing

`GET /files` lists one folder by default. Its query shapes the answer:

| Parameter | What it does |
|---|---|
| `path` | The folder, or the server folder when absent |
| `depth` | Levels to open, 1–5. With 1, the folder alone |
| `pattern` | A glob relative to `path`: only matching files show, and only the folders leading to them |
| `collapseAt` | A subfolder with more entries than this stays closed, 50 by default |
| `limit` | Entries per page, 1–1000, 200 by default |
| `cursor` | The `nextCursor` of the previous page |

Entries come in the order of a walk: a folder, then what it holds, folders before files, by name. Each says its `depth`, 1 for what `path` itself holds.

A subfolder with thousands of files, like `world/region`, would bury the rest, so it stays closed and comes with `collapsed` instead:

```json
{ "name": "region", "path": "world/region", "directory": true, "depth": 2,
  "collapsed": { "files": 3214, "folders": 0, "size": 9123456789, "sizeAtLeast": false,
                 "extensions": [{ "extension": "mca", "files": 3214 }] } }
```

WorldAPI counts a closed folder by walking it, for at most a second, and five seconds per page in all. When time runs out, `sizeAtLeast` is `true` and every number is a lower bound. The folder `path` names always opens, however big: list `world/region` to see its files.

`pattern` takes the globs `files.hidden` does, plus `{a,b}` for choices and `[abc]` for one of some characters, in any letter case. `*.yml` finds YAML files at any depth the tree opens, `**/config.yml` every `config.yml`, `*.{yml,yaml}` both spellings. Within a closed folder, `collapsed` counts only what matches.

A page holds `limit` entries. When more follow, `nextCursor` carries on and `truncated` is `true`. Pages continue after the last entry shown, so a file added or removed meanwhile doesn’t make the next page repeat or skip the others.

Folders under `logs/` open only with `logs:read`, a world’s player folders only with `players:private`, the rest with `files:read`. What WorldAPI never shares stays out of entries and counts alike.

## Text and binary files

Any text file reads, whatever its name: `.env`, a plugin’s `.db` export, a script. A binary file, one with a NUL byte in its first 8 KiB like a jar or a region file, answers 400 `binary_file` with its size, since it has no lines to show. Download it instead.

## NBT as SNBT

The game keeps a world’s settings, its players, and its structures in NBT: `level.dat`, `players/data/*.dat`, `data/*.dat`, `.nbt` structures. `/files/read` turns a `.dat`, `.dat_old`, or `.nbt` file into SNBT, the text the game’s commands take, gzipped or not, and marks the answer `"format": "snbt"`:

```
1	{
2	    Data: {
3	        difficulty_settings: {locked: 0b, difficulty: "easy", hardcore: 0b},
4	        spawn: {pos: [I; 0, -60, 0], pitch: 0.0f, yaw: 0.0f, dimension: "minecraft:overworld"},
```

Every compound and long list opens one entry per line, and one that fits on a line stays on it, so `grep=diamond` finds an item with its slot and count. Long arrays wrap. `offset`, `limit`, `tail`, and `grep` work as on any text, and `sha256` is the hash of the file’s own bytes, as `/files/download` gives it.

SNBT is for reading: the answer says `writable: false`. To change an NBT file, replace it whole with `PUT /files/upload`. A file over 16 MiB unpacked answers 413 `too_large`, and a `.dat` that isn’t NBT reads as text, or answers `binary_file` when it’s binary. Region files (`.mca`) stay binary: download them.

## Player files

A world’s player files say where each player stands and what they carry, so they need `players:private` on top of `files:read`, as the players’ endpoints do: `players/` next to a `level.dat`, where the game keeps `data`, `advancements`, and `stats` since 26.1, and the older `playerdata`, `advancements`, and `stats` beside it. A copy of a world counts too, since WorldAPI tells a world by its `level.dat`.

Without `players:private`, reading, listing, or downloading such a path answers 403 `missing_scope`. The folder still shows in its world’s listing, closed, while searches and zips of the world leave what’s inside out. Writes, moves, and copies of these files need it too.

## Downloading

`GET /files/download` hands you files to keep: one file as it is, or a folder, or several, as a zip.

| Parameter | What it does |
|---|---|
| `path` | A file or folder. Repeat it for several, up to 50: `?path=world&path=server.properties`. The server folder when absent |
| `name` | A glob relative to each `path`, as in “Searching”: only matching files go in, and empty folders stay out |

One `path` naming a file comes byte for byte as `application/octet-stream`, with its name in `Content-Disposition` and its SHA-256 in hex in `X-SHA256`, the same hash `/files/read` gives:

```sh
curl -OJ -H "Authorization: Bearer $TOKEN" "$API/files/download?path=world/level.dat"
```

Anything else comes as a zip (`application/zip`), written as WorldAPI reads, never held whole in memory. Windows Explorer, macOS, and Linux (`unzip`, `bsdtar`) open it without extra programs. Entries keep their paths relative to the server folder, like `world/region/r.0.0.mca`, and their modification times. Region files, jars, and other compressed files go in as they are, so a world zips fast.

The zip holds only what you could read one by one: `logs/` with `logs:read`, a world’s player files with `players:private`, the rest with `files:read`, and nothing WorldAPI never shares. Asking for a closed path itself answers 403, as `/files/read` does.

WorldAPI counts the size before it sends a byte. Over `limits.maxDownloadBytes` (2 GiB) or 200,000 files, it answers 413 `too_large` with the size it found: narrow `path`, pick files with `name`, or raise the limit. Nothing to send, such as a `name` that matches no file, answers 404.

A running server writes a world’s files as it goes, so a world copied mid-save can come out torn. Call `POST /server/save` first, which needs `server:control`, then download the world.

## Uploading

`PUT /files/upload` puts a file you have into the server folder: a jar, a data pack, an image, a folder of configs. `POST /files/fetch` has WorldAPI download one itself, such as a plugin from Modrinth, so your agent doesn’t pass it through.

### From the request

The body is the file’s bytes as `application/octet-stream`, and the settings go in the query:

```sh
curl -X PUT -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/octet-stream" \
  --data-binary @Chunky-1.4.jar "$API/files/upload?path=plugins/Chunky.jar&overwrite=true"
```

| Parameter | What it does |
|---|---|
| `path` | Where the file goes. With `extract`, the folder the zip unpacks into |
| `overwrite` | Replace a file that’s there. Without it, a file in the way answers 409 `file_exists`. A folder in the way always does |
| `sha256` | The SHA-256 the body must have, in hex. A body that doesn’t match answers 400 `sha256_mismatch`, and nothing is written |
| `expectedSha256` | The `sha256` of the file there now, from `/files/read`: the upload fails with 409 `file_changed` when someone changed it since |
| `extract` | The body is a zip: unpack it into the folder `path` (see “Zips” below) |
| `createFolders` | Make the folders on the way to `path` instead of answering 400 `folder_not_found` |
| `dryRun` | Check everything and answer what the upload would do, writing nothing |
| `force` | Write a text config even when it doesn’t parse |

An upload takes up to `limits.maxUploadBytes` (512 MiB), whatever `http.maxBodyBytes` says, and a bigger one answers 413 `too_large`. Behind a reverse proxy, its own limit counts too: nginx stops at 1 MiB unless you raise it. [Reverse proxy](Reverse-proxy#uploads-past-the-proxy) shows where to change it.

### Text and binary files

What the upload holds decides how it’s written:

- **Text**, valid UTF-8 without a NUL byte, up to `limits.maxBackupBytes` (8 MiB), goes through what `PUT /files/write` does. Its syntax is checked by its extension, as in [“The syntax check”](#the-syntax-check), the previous version goes to the backups, and the answer shows the `diff` with `text: true`. `ops.json` and the other lists go through the server.
- **Anything else**, like a jar, an image, or a world file, is written beside the target under a temporary name and moved into place at once, so the server never sees half a file. It replaces the old file without a copy: there’s nothing to diff, and a jar you replaced is one download away.

The answer carries the `path`, the `size`, and the `sha256` of what arrived, and `apply` says how the change takes effect: a plugin’s or a mod’s jar needs a restart, and a data pack `minecraft:reload`.

### Zips

With `extract=true`, the body is a zip that WorldAPI unpacks into the folder `path`, made when missing. That’s how a data pack or a plugin’s folder of configs goes in at once:

```sh
curl -X PUT -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/octet-stream" \
  --data-binary @my-pack.zip "$API/files/upload?path=world/datapacks/my-pack&extract=true"
```

WorldAPI checks every entry before it writes anything:

- An entry that would land outside the folder, through `..`, an absolute path, or a drive letter like `C:`, answers 400 `unsafe_entry`. This stops the “zip slip” trick of overwriting files elsewhere.
- Each file must be one a write may make: not under `logs/`, not in WorldAPI’s folder or `files.hidden`, not a list the server keeps in memory. A program inside needs `host:execute`, and `ops.json` or `permissions.yml` `server:console`, as if you uploaded it alone.
- A file already there stays unless `overwrite`: the answer names the first few. With `overwrite`, the text of each file it replaces goes to the backups.
- A config inside is parsed as a text upload would be, and `force` lets a broken one through.
- At most `limits.maxExtractFiles` files (20,000) and `limits.maxExtractBytes` (1 GiB) unpacked. WorldAPI counts the bytes as they come out too, since a zip can claim sizes it doesn’t keep, and past either limit it answers 413 `too_large` and writes nothing.

The files unpack beside the folder first. A new folder then appears whole, and in one that exists, each file replaces its old one at once. `__MACOSX/` and `.DS_Store`, which macOS adds to every zip, stay out. The answer’s `extracted` counts the `files`, the `folders` made, and the `bytes`, and lists the `paths` and what it `replaced`.

### From the internet

`POST /files/fetch` takes the same settings as JSON, with the address in `url`:

```json
{ "url": "https://cdn.modrinth.com/data/fALzjamp/versions/abc/Chunky-1.4.jar",
  "path": "plugins/Chunky.jar", "overwrite": true }
```

`extract`, `createFolders`, `expectedSha256`, and `force` work as for an upload. There’s no dry run: it would download for nothing.

- `http://` and `https://` addresses. `files.fetch.httpsOnly: true` in `config.yml` takes `https://` alone.
- An address that names or resolves to this machine or a private network, like `127.0.0.1`, `192.168.1.10`, or a cloud’s metadata service, answers 400 `address_refused`, so a token can’t reach what sits behind the server. To fetch from your own network, such as a NAS at home, set `files.fetch.privateAddresses: true`: then anyone with `files:write` can also read what those machines serve. `webhooks.allowPrivateAddresses` doesn’t count here.
- WorldAPI follows up to 5 redirects and checks each one the same way before it connects.
- A download may take 5 minutes (504 `fetch_timeout`), and it brings at most `limits.maxUploadBytes`. A source that answers an error, or breaks off, answers 502 `fetch_failed`.
- Give `sha256` when you know it, and a download that doesn’t match is thrown away. Modrinth lists SHA-1 and SHA-512 but not SHA-256, so for its files, HTTPS to its CDN vouches for what arrives. Over plain `http://`, a `sha256` is the only proof that nobody changed the file on the way.

WorldAPI checks the path and your permissions before it downloads a byte, so a jar without `host:execute` never leaves the source. The answer’s `source` names the address after redirects and the `contentType` it sent.

### Permissions and the audit log

Uploads and fetches need `files:write`, and a program, like a jar in `plugins/`, needs `host:execute` on top. Only `owner` has both by default. Each upload leaves a line in the audit log with the path, the size, and the SHA-256, and a fetch adds its address without the query, which may hold a key. A dry run leaves none.

## Writing

Writing needs `files:write`, which only the `owner` group has unless you add it elsewhere. Any file takes text, whatever its extension.

Programs run as code on the host: jars, classes, and `.sh`, `.bat`, `.cmd`, `.ps1`, `.exe`, `.so`, `.dll`, and `.dylib` files, in any letter case. Writing one, or moving, copying, or deleting one, needs `host:execute` on top, which also only `owner` has, and without it the write answers 403 `missing_scope`. `/files/read` then says `writable: false` with the reason.

- `POST /files/edit` replaces exact text. Each `oldText` must be found once unless `replaceAll`, and either all edits apply or none. An edit that misses shows the closest text and what differs, as [below](#when-an-edit-misses).
- `POST /files/set` sets keys by dotted path in YAML (comments kept), `.properties` (only the lines it sets change), or JSON. `null` removes a key.
- `PUT /files/write` replaces a file whole or creates one. A new file’s folder must exist, or it answers `400 folder_not_found`. Add `"createFolders": true` to make the folders on the way.

Send the `sha256` from `/files/read` as `expectedSha256`, and a write fails with `409 file_changed` when someone changed the file since.

### When an edit misses

Copy `oldText` from `/files/read` without the line numbers. If you leave them in, WorldAPI takes them out of `oldText` and `newText` when the text without them appears exactly once, and says so in `warnings`.

An `oldText` that isn’t in the file answers `400 edit_not_found` with `error.edit`. WorldAPI looks for the text again without spaces and kinds of quotes, then line by line, and names what differs in `reasons`:

| Reason | What differs |
|---|---|
| `indentation` | The file indents the lines more or less, and the message says by how many spaces |
| `tabs` | Tabs on one side, spaces on the other |
| `trailing_spaces` | Spaces at the end of a line |
| `quotes` | `'` against `"`, or straight quotes against curly ones |
| `line_endings` | `oldText` has CRLF line breaks, the file LF |
| `spaces` | Spaces inside a line, like `a:  1` against `a: 1` |
| `line_breaks` | Lines joined, split, or blank lines added or missing |
| `text` | The words themselves, on the line the message names |
| `nothing_similar` | Nothing in the file looks like `oldText` |
| `line_numbers` | Comes first when the line numbers were taken out and the text still didn’t match |

`line` and `endLine` mark the closest text, and `closest` shows it with two lines around it, numbered as `/files/read` shows them. The message carries the same fragment, so a client that shows only the message still sees it.

```json
{
  "error": {
    "code": "edit_not_found",
    "message": "edits[0].oldText isn't in the file. Lines 3–4 come closest, but the file indents these lines 2 spaces more. Copy oldText from these lines without their numbers:\n1\troot:\n…",
    "edit": {
      "index": 0,
      "reasons": ["indentation"],
      "line": 3,
      "endLine": 4,
      "closest": "1\troot:\n2\t  child:\n3\t    a: 1\n4\t    b: \"two\"\n5\tlist:\n"
    }
  }
}
```

An `oldText` found more than once answers `400 edit_not_unique` with `count` and `lines`, the line each match starts on, the first 20. Add a neighbouring line to `oldText`, or set `replaceAll`.

`index` names the edit that failed. None of the edits was applied, and an edit after the first is looked for in the text the edits before it would leave, so its line numbers count in that text.

### The diff and the dry run

Every write answers with what it changed in `diff`, as `diff -u` prints it: hunks under `@@ -a,b +c,d @@` with three unchanged lines around each change, so you see the change without reading the file again. A diff over 8 KiB stops at a line and says `diffTruncated: true`. `added` and `removed` count the lines of the whole diff.

```json
{
  "path": "server.properties",
  "sha256": "9f2c…",
  "added": 1,
  "removed": 1,
  "diff": "--- a/server.properties\n+++ b/server.properties\n@@ -3,7 +3,7 @@\n difficulty=normal\n-pvp=true\n+pvp=false\n …",
  "dryRun": true
}
```

Add `"dryRun": true` to `/files/write`, `/files/edit`, or `/files/set` to see a change before you make it. WorldAPI checks everything a write checks: the permissions, `expectedSha256` (a stale one answers 409), the edits, and the syntax. It then answers with the diff and the `sha256` the file would have, but writes nothing, keeps no backup, and leaves nothing in the audit log unless it refused. A dry run of `ops.json` and the other lists shows the diff of the text you sent and applies nothing.

### The syntax check

Before a write, WorldAPI parses what the file would hold, so a broken config never reaches a plugin that would refuse it or fall back to its defaults. The extension picks the parser:

| Extension | Checked as |
|---|---|
| `yml`, `yaml` | YAML: syntax, indentation (tabs included), and a key given twice in one section |
| `json`, `mcmeta` | Strict JSON: no comments, no trailing commas |
| `conf`, `hocon` | HOCON, without following `include` |
| `toml` | TOML 1.0, a table or key given twice included |
| `properties` | Only the `\u` escapes, the one thing that makes Java refuse the whole file |

Other files, `json5` among them, and an empty file go as they are. The answer names the parser in `checkedAs`.

A result that doesn’t parse answers `400 invalid_syntax` and writes nothing, in a dry run too. `error.syntax` says where: the line, the column (HOCON’s parser names only the line), the parser’s message, and the line with three on each side, numbered as `/files/read` shows them.

```json
{
  "error": {
    "code": "invalid_syntax",
    "message": "bukkit.yml wouldn't be valid YAML at line 13, column 1: … Nothing was written: fix the text, or send force: true to write it anyway.",
    "syntax": {
      "format": "yaml",
      "line": 13,
      "column": 1,
      "message": "found character '\\t(TAB)' that cannot start any token. (Do not use \\t(TAB) for indentation)",
      "context": "12\tsettings:\n13\t\tallow-end: true\n14\t  warn-on-overload: true\n…"
    }
  }
}
```

Two cases still write, and say so in `warnings`:

- **`"force": true`** writes a result that doesn’t parse, such as a template with placeholders.
- **A file already broken** before the change takes a change that doesn’t fix it yet, with `already invalid before this change at line N`. You can then fix a file one edit at a time, and the edit that fixes it answers without warnings. Some plugins write their own dialect: Plan’s `config.yml` isn’t valid YAML, so its edits always come with this warning.

## Moving, copying, and deleting

`POST /files/operations` moves, renames, copies, and deletes files and folders, and makes folders. It takes up to 50 operations and runs them in order:

```json
{ "operations": [
  { "op": "mkdir", "path": "plugins/Plan/old" },
  { "op": "move", "path": "plugins/Plan/config.yml", "to": "plugins/Plan/old/config.yml" },
  { "op": "copy", "path": "world/datapacks/mine", "to": "world/datapacks/mine-copy" },
  { "op": "delete", "path": "plugins/Plan/old", "recursive": true }
] }
```

| Operation | What it does |
|---|---|
| `move` | Moves a file or a folder to `to`. A rename is a move within the same folder |
| `copy` | Copies a file, or a folder with everything inside |
| `delete` | Deletes a file, or a folder with `recursive: true` |
| `mkdir` | Makes a folder and every folder on the way to it. A folder already there is fine |

`to` is the new path itself, not a folder to put it in, and its folder must exist: put a `mkdir` first. A file already at `to` stays, and the operation answers `409 file_exists`, unless you send `overwrite: true`. A folder there always stays.

The first failure stops the rest. The answer lists what `ran`, the operation that `failed` with its status and error, and what didn’t run in `notRun`, so you can fix the cause and send the rest again:

```json
{ "ran": [{ "op": "mkdir", "path": "plugins/Plan/old", "files": 0, "folders": 1, "bytes": 0, "created": true, "note": "Made the folder." }],
  "failed": { "op": "move", "path": "plugins/Plan/conifg.yml", "to": "plugins/Plan/old/config.yml", "status": 404,
              "error": { "code": "file_not_found", "message": "No file or folder plugins/Plan/conifg.yml" } },
  "notRun": [{ "op": "delete", "path": "plugins/Plan/old", "recursive": true }] }
```

When the first operation fails, nothing changed, and the call answers with its error, like any other write.

Each operation that ran says how many `files` and `folders` it touched and their `bytes`, and carries `apply` when a rule knows its files, as for a write ([below](#how-a-change-takes-effect)). Deleting a plugin’s jar says to restart, and copying a data pack says to run `minecraft:reload`. Each operation leaves its own line in the audit log, with its paths and what it did.

### What can go back

Before WorldAPI deletes a text file, or replaces one with `overwrite`, the file goes to `plugins/WorldAPI/backups/`, as before a write. The answer names the copy in `backup`. Folders, binary files, and files over `limits.maxBackupBytes` (8 MiB) go for good, and the answer says so with `permanent: true`.

A copy takes up to `limits.maxCopyBytes` (1 GiB), everything inside a folder counted. A bigger one answers `400 too_large` before anything is copied. WorldAPI makes the copy beside `to` and puts it in place at once, so a copy that fails leaves nothing half done. Links aren’t copied: a folder holding one answers `400 link_not_copied`.

### What stays where it is

While the server runs, these answer `409 in_use` with the reason, whether you delete, move, or overwrite them:

| Path | Why |
|---|---|
| The server folder itself | Everything lives in it |
| A world the server has loaded, and every folder holding one, like `world` and `world/dimensions` | The server reads and writes it every tick. What a world holds, like a region file or a data pack, can go |
| `session.lock` | The running server holds a world’s lock |
| `plugins/`, `mods/`, `config/`, and `libraries/` as a whole | Every plugin, mod, config, or library at once. Their files and subfolders can go one by one |

Stop the server, or use the host, to delete a world. A world the server hasn’t loaded, like an old copy, can go.

### Permissions

Operations need `files:write` and keep the rules of a write. Both paths must be writable, and so must every file inside a folder: a folder that holds anything WorldAPI doesn’t share, like a file `files.hidden` lists, answers `403 file_denied` and stays as it is. A copy’s source only needs to be readable, so copying a log needs `logs:read`, while `logs/` itself stays as it is.

- A program, moved, copied, deleted, or made by renaming a file to `.jar` or `.sh`, needs `host:execute` too.
- Deleting, moving, or overwriting `ops.json` or `permissions.yml` needs `server:console`.
- `ops.json`, `whitelist.json`, `banned-players.json`, and `banned-ips.json` stay where they are: the server keeps them in memory and would write them back. Change them with `/files/write`.

## What happens to a write

- Every write keeps the previous version in `plugins/WorldAPI/backups/`, `limits.fileBackups` per file, and goes to the audit log with the lines added and removed. A dry run does neither.
- A change takes effect when whoever reads the file reads it again. The answer’s `apply` says when, as [below](#how-a-change-takes-effect).
- `ops.json`, `whitelist.json`, `banned-players.json`, and `banned-ips.json` go through the server: WorldAPI reads the new content as the list it should become, adds and removes entries to match, and the server saves the file in its own format. Writing `ops.json` or `permissions.yml` also needs `server:console`, as `PATCH /server/ops` does: Bukkit grants the nodes in `permissions.yml`, `worldapi.*` among them. Anything under `logs/` needs `logs:read`, however the path is spelled.

### How a change takes effect

Every write, a dry run too, answers with `apply`: what the change needs before the server uses it. WorldAPI runs nothing itself, so you or your agent decide.

```json
"apply": { "how": "command", "command": "plan reload", "reason": "Plan reads its files at start and on /plan reload." }
```

| `how` | What to do |
|---|---|
| `none` | Nothing: the server already uses the change |
| `command` | Run `command` in the console, through `POST /server/commands` |
| `restart` | Restart the server, through `POST /server/restart` |

WorldAPI decides by the file:

| File | Paper | Fabric and NeoForge |
|---|---|---|
| `ops.json`, `whitelist.json`, `banned-players.json`, `banned-ips.json` | `none`: the server applied the list | `none` |
| `<world>/datapacks/**` | `command`: `minecraft:reload` | `command`: `minecraft:reload` |
| `server.properties` | `restart` | `restart` |
| `bukkit.yml`, `spigot.yml`, `commands.yml`, `help.yml`, `permissions.yml`, `config/paper-*.yml`, `<world>/paper-world.yml` | `restart` | – |
| A plugin’s folder, like `plugins/Plan/**` | `command` with the plugin’s reload command, else `restart` | – |
| A mod’s config, like `config/chunky/**` | – | `command` with the mod’s reload command, like `chunky reload` |
| A config NeoForge watches | – | `none` |
| Any other file in `config/` | – | `restart` |
| A jar in `plugins/` or `mods/` | `restart` | `restart` |

A plugin’s reload command comes from the commands the server knows: one of the plugin’s own named like `mobsreload`, or a `reload` subcommand that its usage or its tab completion shows, which gives `plan reload`. A mod’s comes the same way from its usage: a config in `config/` belongs to the mod whose id starts its name. A plugin or a mod without one needs a restart.

NeoForge watches the configs mods register with it, like `config/neoforge-synced.toml` and `config/neoforge-local.toml`, and reads one again as soon as its file changes. A startup config is the exception: it needs a restart. So does a value the mod marks as needing one, and every config when `disableConfigWatcher` is on in `config/fml.toml`.

When no rule knows the file, `apply` is absent, and `note` says what it can.

## Never shared, never written

- Never shared: WorldAPI’s own folder (its tokens, accounts, and database), its backups, anything a link leads to outside the server folder, and what you list in `files.hidden`. These don’t show in `GET /files` either.
- Never written: `logs/`, `usercache.json`, and `version_history.json`, which the server writes by itself. Each file says why it stays read-only in `readOnlyReason`.

### Hiding more

`files.hidden` in `config.yml` takes glob patterns. `/worldapi reload` applies them.

```yaml
files:
  hidden: ["*.db", "secrets", "plugins/LuckPerms/**"]
```

- A pattern without a slash matches a file or folder of that name at any depth: `*.db`, `secrets`.
- A pattern with a slash matches from the server folder: `plugins/LuckPerms/**`, `world/playerdata/*.dat`.
- `*` matches within one folder, `**` across any number, `?` one character, `[abc]` one of those (`[!abc]` none of them), and `{a,b}` either choice. Letter case doesn’t matter, and a hidden folder hides everything in it.

`files:read` reads every other file, other plugins’ database passwords and API keys included. Hide those, or give `files:read` only to people you’d trust with them.

Next: [Access control](API-Access-control).
