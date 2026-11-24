WorldAPI serves a panel at `/admin`, next to the API. It shows the load live, streams the console with a command line that suggests the server's commands as you type and shows the usage of the one you picked, follows and writes to chat (private messages too, with `logs:read`, and by player or channel), and lets you look through worlds, players, files, and plugins (with what each shares through the expansion API and how many commands it has), and manage tokens, MCP connections, webhooks, accounts, groups, and the audit log. Each account sees only what its groups allow.

![The overview: TPS, tick time, heap, and CPU over the last minutes, and the load of each world](images/overview.png)

![The console in the dark theme: the server's log live, warnings and errors in color, and a command line below](images/console-dark.png)

## Where to open it

- Through an SSH tunnel: `ssh -L 8110:localhost:8110 you@your-server`, then `http://localhost:8110/admin/`.
- Behind a proxy: `https://<your-domain>/worldapi/admin/`. [Reverse proxy](Reverse-proxy) sets that up.

Set `panel.publicUrl` in `config.yml` to that outside address, like `https://mc.example.com/worldapi`. `/worldapi admin` then sends a link that opens the panel with the code filled in.

## Your first account

1. In game, run `/worldapi admin`. The code works for 30 minutes.
2. Open the panel, choose “I have a code”, and enter it with a password of at least 10 characters.
3. The account takes your player name. The first account joins `owner`, later ones `admin`, or the group you name: `/worldapi admin moderator`.

The console can't run `/worldapi admin`: a code goes to a player, who then owns the account.

## Invite someone

An owner or admin invites people from the Accounts page. The invite is a code the person enters with a name and a password.

## A forgotten password

- Run `/worldapi admin` again: the code sets a new password for your account.
- Or ask another admin: the Accounts page makes a reset code for any account.

## Webhooks

**Access → Webhooks** lists every webhook with its service, language, and events, and a switch that pauses it. **New webhook** connects Discord, Slack, Telegram, Microsoft Teams, Google Chat, or your own URL. For Telegram, paste the bot token and press **Find chats**. Each row sends a test message, edits the events, language, and wording, or deletes the webhook. The page needs `webhooks:manage`.

![The Webhooks page with six webhooks](images/webhooks.png)

[Webhooks](Webhooks) explains each service step by step.

## MCP connections

**Access → Tokens → New token** has two tabs. **Token** makes a plain one, and **AI agent (MCP)** makes a token with a ready setup for Claude Code, Codex, Cursor, OpenCode, or any MCP client. Pick a tab per client, and turn on **This project only** to keep the server out of your other projects. The token and the setup show only once, so copy them before you press **Done**.

![The Tokens page: tokens from config.yml, MCP connections, and an expired token](images/tokens.png)

![The setup for Cursor in one project, with the token inside and a reminder to keep the file out of git](images/mcp-setup.png)

The setup points at the address your browser uses. [MCP](MCP) says where each client's setup goes.

## Item icons

The panel shows items with the game's own icons. The game's textures can't ship in the jar, so WorldAPI downloads the client for the server's version from Mojang once, about 30 MB, into `plugins/WorldAPI/cache`. `panel.icons: false` turns that off.

## How it keeps you safe

Passwords are stored as salted PBKDF2 hashes, and sessions as SHA-256 digests of the cookie. The cookie is HttpOnly and SameSite=Strict, the panel's writes carry a header no other site can send, sign-in attempts are rate-limited, and the panel loads nothing from other sites.

Next: [Webhooks](Webhooks).
