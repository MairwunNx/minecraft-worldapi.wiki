WorldAPI puts a Minecraft server on HTTP, on Paper, Fabric, or NeoForge, and the world you play alone too. One jar gives sites, bots, and AI agents a REST API and a live WebSocket feed of the world, the players, and their statistics, plus an admin panel in the browser. This wiki is the manual: start at the top of your list and follow the “Next” links.

## For players and server owners

1. [Installation](Installation): put the jar on your server.
   Playing alone? [Singleplayer](Singleplayer) connects an AI agent to your world in two minutes.
2. [First steps](First-steps): your first request, your first token, and the admin panel.
3. [Tokens and permissions](Tokens-and-permissions): who may read and change what.
4. [Admin panel](Admin-panel): accounts, invites, forgotten passwords, webhooks, and MCP connections.
5. [Webhooks](Webhooks): joins, deaths, and raids in Discord, Telegram, Slack, Teams, or Google Chat.
6. [Configuration](Configuration): every section of `config.yml`, and your own database.
7. [Reverse proxy](Reverse-proxy): HTTPS with Caddy or nginx, before you open it to the internet.
8. [Security](Security): what WorldAPI guards, and what stays up to you.
9. [Monitoring](Monitoring): Prometheus, Grafana, and Plan.
10. [MCP](MCP): connect an AI client to your server in one click.
11. [FAQ](FAQ): short answers and known limits.

## For developers

- [REST API](REST-API): conventions, errors, paging, and examples. Then by area:
  [Server](API-Server), [Worlds and blocks](API-Worlds-and-blocks), [Players](API-Players),
  [Leaderboards](API-Leaderboards), [Events](API-Events), [Files](API-Files), [Access control](API-Access-control).
- [WebSocket](WebSocket): live topics, snapshots, and the protocol.
- [Extensions](Extensions): other plugins’ data, as clients read it.
- [Expansions](Expansions): share your plugin’s data through WorldAPI with the expansion API, a small Java library.
- [Java scripts](Java-scripts): run Java on the server, for those you’d trust with SSH.
- [Building from source](Building-from-source), [Architecture](Architecture), [Development](Development), [Releasing](Releasing).
