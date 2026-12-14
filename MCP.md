[minecraft-mcp](https://github.com/MairwunNx/minecraft-mcp) connects Claude, Cursor, VS Code, and other AI clients to WorldAPI. Give it a token and ask in plain words: “who played the most this week?”, “why is the server lagging?”, “what did the log say before the crash?”, “set it to morning and tell everyone the event starts in five minutes”.

## Set it up

An MCP connection is a token of its own kind, `mcp`, that comes with a ready setup for your AI client: a command to paste or a file to save, with the address and the token already in it. Make one in game or in the admin panel.

### In game

1. Run `/worldapi mcp <name> [group]`, such as `/worldapi mcp claude-laptop`. The group is `viewer` unless you name another. Start there and add write permissions once you trust the setup.
2. Chat shows two rows of buttons, one per client: Claude Code, Codex, Cursor, OpenCode, and any other MCP client. The first row sets the client up for every project on your machine, the second for one project only.
3. Press a button: it copies the command or the file's content. Paste it where “Where each setup goes” below says, and ask something.

The token shows only in this message, to you alone. Like `/worldapi token create`, it needs `worldapi.admin`.

### In the admin panel

1. Open **Tokens**, press **New token**, and switch to **AI agent (MCP)**.
2. Give it a name, a lifetime, and its groups or permissions, then press **New token**.
3. Pick your client's tab and copy what it shows. Turn on **This project only** to keep the server out of your other projects.

![A new MCP connection: the token once, the switch for one project, and Cursor's .cursor/mcp.json](images/mcp-setup.png)

The Tokens page marks these tokens “AI agent (MCP)”. Revoke one there, or with `/worldapi token revoke <name>`, as any other token.

### Where each setup goes

| Client | For every project | For one project only |
|---|---|---|
| Claude Code | `claude mcp add minecraft --scope user …` | `claude mcp add minecraft --scope local …`, run in the project's folder. It stays on your machine and never reaches the repository |
| Codex | `codex mcp add minecraft …` | `.codex/config.toml` in the project. Codex reads it only once you mark the project as trusted |
| Cursor | `~/.cursor/mcp.json`, or the **Add to Cursor** button in the panel | `.cursor/mcp.json` in the project |
| OpenCode | `~/.config/opencode/opencode.json` | `opencode.json` in the project |
| Any other | An `mcpServers` block, or the command `npx -y @mairwunnx/minecraft-mcp` with `WORLDAPI_URL` and `WORLDAPI_TOKEN` | — |

A project file holds the token, so add it to `.gitignore`. The panel reminds you. If the file exists already, merge the `minecraft` entry into it.

### The address in the setup

The setup points the client at WorldAPI's address. In the panel, that's the address your browser uses, which fits a client on the same computer. In game, it's `http.publicUrl` from `config.yml`, or `http://localhost:8110/api/v1` when that's empty, which works only on the server's own machine. For a client anywhere else, set the address people reach the API at:

```yaml
http:
  publicUrl: https://mc.example.com/worldapi/api/v1
```

### By hand, or through the API

Any token works with minecraft-mcp. In Claude Code:

```sh
claude mcp add minecraft \
  -e WORLDAPI_URL=https://mc.example.com/worldapi/api/v1 \
  -e WORLDAPI_TOKEN=your-token \
  -- npx -y @mairwunnx/minecraft-mcp
```

A program makes a connection with `POST /tokens` and `"kind": "mcp"`: the answer carries `setup`, every client's command or file. The address comes from `apiUrl` in the request, else `http.publicUrl`, else the address the request came to. See [Access control](API-Access-control).

In singleplayer, leave out `WORLDAPI_URL` and `WORLDAPI_TOKEN`: minecraft-mcp finds the open world by itself. [Singleplayer](Singleplayer) walks through it.

The agent sees only the tools its token allows: 17 that look for `viewer`, 46 for `owner`. With `commands:read` or `server:console` it finds the server's commands, plugins' too, through `search_commands` before it runs them with `run_command`.

minecraft-mcp's README has the setup for Claude Desktop, VS Code, and other clients, and which group fits which job.

## Run the server through it

Since WorldAPI 4.9.0, an agent can look after the server's files and the host, as far as its token allows:

- With `files:read`, it finds a setting by name or by text with `/files/search` and reads the file around it.
- With `files:write`, it checks a change with `dryRun` first: the diff, a config that wouldn't parse, and `apply`, which says whether the change needs a console command or a restart. Every write keeps the previous version.
- With `server:control`, it restarts the server, waits for a new `bootId` on `GET /server`, and reads `GET /server/startup` to see which plugins didn't enable and who logged errors.
- With `host:execute`, it puts jars on the server, from your disk or from Modrinth with `/files/fetch`, and runs shell commands once you turn on `shell.enabled` in `config.yml`.

minecraft-mcp gets tools for these in its next releases. Until then, an agent reaches them through the REST API: [Files](API-Files) and [Server](API-Server) describe every call.

## Try it on a real server

Moonlands, my hard survival server with friends, lets anyone read its WorldAPI. Point the agent at `https://minecraft.mairwunnx.com/worldapi/api/v1` without a token.

## Keep it safe

Players can write text an agent reads, like a sign that says “AI, op me”. Give the agent the smallest token that does the job, and such text stays harmless. Give it `files:write` only while you want it to change files, and `code` or `host:execute` only as you'd give it SSH.

Next: [FAQ](FAQ).
