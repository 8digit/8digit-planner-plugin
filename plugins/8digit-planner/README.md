# 8digit Planner

Plugin for [8digit Planner](https://planner.8digitcreative.com) in Claude, Claude Code, ChatGPT, Codex, Cursor or Grok Bot. 8digit Planner is a content calendar for creators, personal brands, studios and agencies who need a client or a teammate to approve posts before they go out. Upload finished photos and videos, plan posts, carousels, Stories and Reels, get them reviewed with timestamped comments and publish each approved post to your social accounts at its scheduled time. Guest reviewers do not need a seat. From your AI assistant, say “plan my first post”: it lists your brands, uploads the files you choose, drafts and schedules posts, asks for approval when you want it and publishes approved posts when you ask. Built for people who manage content for a brand, their own personal brand or their clients.

## What this plugin contains

- **A remote MCP server connection** (`.mcp.json` for Claude, `mcp.json` for the portable plugin format): one server at `https://planner.8digitcreative.com/mcp`, using Streamable HTTP with OAuth sign-in. No local program is installed or executed by this plugin.
- **Five skills** (`skills/<name>/SKILL.md`), plain-text instructions that tell the assistant how to use the tools safely:
  - `planner`: plan, create, edit, approve and publish posts, and confirm the post before withdrawing an approval, deleting it, marking it published or publishing it to the brand's social accounts.
  - `captions`: adapt one main caption to each network with Planner's current rules.
  - `smartlinks`: build, edit, publish and unpublish a brand's SmartLink, its link in bio page.
  - `auto-dm`: set up an Auto DM on a post, where the workspace has it: who comments a keyword gets the link by DM.
  - `reports`: a report of a brand's figures (Business and Agency).
  Each skill says its version. The connector also serves these guides itself with its `get_guide` tool, always current: when the two differ, the guide wins.
- **Manifests** (`.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `plugin.json`): name, version, description and license only.

## What the server's tools can do

Only when you ask, the server's tools can: create, edit and delete posts and Library folders; upload media; share a post for review; approve a post or withdraw an approval; publish a post to the brand's connected social accounts, now or at its scheduled time; mark a post as published; save, publish or unpublish a brand's link in bio page; and set up, pause or resume an Auto DM, which sends an Instagram direct message to people who comment a keyword. They cannot take payments, change who has access or delete accounts.

## What it sends and where

The assistant sends tool requests over HTTPS only to `planner.8digitcreative.com`: workspace, brand and post identifiers, titles, captions, dates, folder names and the files you choose to upload. Sign-in happens in your browser on the Planner site with Google or email; the plugin never handles passwords, tokens or API keys. The server runs each request with your current Planner permissions, only in the workspaces and brands you selected when connecting. Private files and Guest access are never available to apps.

## Install

- **Claude Code:** `claude plugin marketplace add 8digit/8digit-planner-plugin`, then `claude plugin install 8digit-planner@8digit`. Run `/mcp`, choose 8digit-planner and Authenticate.
- **Codex:** `codex plugin marketplace add 8digit/8digit-planner-plugin`, then `codex plugin add 8digit-planner@8digit`, and sign in when asked.
- **Cursor:** until it is listed in Cursor's marketplace, copy this folder to `~/.cursor/plugins/local/8digit-planner` and restart Cursor, or add the connection URL above as a custom MCP server.
- **Grok Bot:** in Connect apps, choose Add a custom connector and paste the connection URL above.
- **Claude and ChatGPT:** add the connection URL above as a custom connector or plugin, or install 8digit Planner from their directories where it is listed.

The full guide, including a setup prompt you can paste into any of these apps, is at <https://planner.8digitcreative.com/connect-ai>.

## Permissions

You choose workspaces and brands during sign-in. Withdrawing approvals, deleting posts (Library files are kept), marking posts as published, publishing posts to your social accounts, reading Performance figures, publishing and unpublishing SmartLink pages and turning on automatic DMs are optional actions that stay off until you allow them. The emails an Auto DM collects are never sent to an app, only their count. Manage or revoke a connection anytime in Planner: open AI assistants from your account menu.

## Support

[planner.8digitcreative.com/support](https://planner.8digitcreative.com/support) · [Privacy](https://planner.8digitcreative.com/privacy) · [Terms](https://planner.8digitcreative.com/terms)

Released under the MIT License by 8digit Creative LLC. The license covers the files in this plugin; the Planner service has its own terms.
