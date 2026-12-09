# 8digit Planner plugin

Official plugin for [8digit Planner](https://planner.8digitcreative.com). It connects Claude, Claude Code, ChatGPT, Codex, Cursor and Grok Bot to your Planner workspaces through Planner's remote MCP server and adds five skills: Planner, captions for each network, SmartLinks (link in bio), Auto DM and reports. 8digit Planner is a content calendar for creators, personal brands, studios and agencies who need a client or a teammate to approve posts before they go out. Upload finished photos and videos, plan posts, carousels, Stories and Reels, get them reviewed with timestamped comments and publish each approved post to your social accounts at its scheduled time. Guest reviewers do not need a seat. From your AI assistant, say “plan my first post”: it lists your brands, uploads the files you choose, drafts and schedules posts, asks for approval when you want it and publishes approved posts when you ask. Built for people who manage content for a brand, their own personal brand or their clients.

This repository is also a plugin marketplace named `8digit` for Claude Code, Codex and Cursor.

## Install

Installing from this repository is the fastest way to get a new version: it never waits for a directory's review. The directories of Claude and ChatGPT list the same plugin once each one approves the version.

**Claude Code**

```sh
claude plugin marketplace add 8digit/8digit-planner-plugin
claude plugin install 8digit-planner@8digit
```

Then run `/mcp`, choose `8digit-planner` and Authenticate.

**Codex**

```sh
codex plugin marketplace add 8digit/8digit-planner-plugin
codex plugin add 8digit-planner@8digit
```

To update later in Claude Code: `claude plugin marketplace update 8digit`, then `claude plugin update 8digit-planner@8digit`.

**Cursor**

Until the plugin is listed in Cursor's marketplace, clone this repository and copy the plugin into Cursor's local plugins folder, then restart Cursor:

```sh
git clone https://github.com/8digit/8digit-planner-plugin
mkdir -p ~/.cursor/plugins/local
cp -R 8digit-planner-plugin/plugins/8digit-planner ~/.cursor/plugins/local/
```

Or add only the connection: in Cursor's settings, add a custom MCP server with the address `https://planner.8digitcreative.com/mcp` and sign in.

**Grok Bot:** in Connect apps, choose Add a custom connector, paste `https://planner.8digitcreative.com/mcp` and sign in.

**Claude (web, desktop, Cowork) and ChatGPT:** add `https://planner.8digitcreative.com/mcp` as a custom connector or plugin, or install 8digit Planner from their directories where it is listed. Step-by-step guide and a setup prompt: <https://planner.8digitcreative.com/connect-ai>.

## Contents

| Path | Purpose |
| --- | --- |
| `plugins/8digit-planner/` | The plugin: MCP connection, five skills, manifests, README and license |
| `.claude-plugin/marketplace.json` | Claude Code marketplace |
| `.agents/plugins/marketplace.json` | Codex marketplace |
| `.cursor-plugin/marketplace.json` | Cursor and Grok Bot marketplace |

The plugin contains configuration and instructions only. It installs and runs no local code; every request goes over HTTPS to `planner.8digitcreative.com` with your own sign-in and permissions. When you ask, the server's tools can create, edit and delete posts and Library folders, approve posts, publish them to your connected social accounts, publish a link in bio page and send Instagram direct messages through an Auto DM; they cannot take payments, change who has access or delete accounts. See the [plugin README](plugins/8digit-planner/README.md) for exactly what it sends and what its tools can do.

## License

MIT, © 2026 8digit Creative LLC. The license covers the files in this repository; the Planner service itself is governed by its [terms](https://planner.8digitcreative.com/terms).
