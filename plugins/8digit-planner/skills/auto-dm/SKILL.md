---
name: auto-dm
description: Set up, edit, pause, resume or delete an Auto DM in 8digit Planner: whoever comments a keyword on a brand's Instagram post gets the link by DM, optionally asking for their email. Use when asked to automate a post's comments or DMs.
---

# Auto DM: automatic DMs from a post's comments

> 8digit Planner plugin, version 3.5.0. When the connector offers `get_guide`, call it with `topic: "auto_dm"` first and follow what it returns: the guide is newer than this file and wins over it.

An automation belongs to one post of the brand's Instagram account (or a Facebook Page, where the workspace has it). When someone comments with one of its keywords, Planner replies to the comment if asked and sends that person a DM with a button; tapping it delivers the content link. It answers real people on the brand's behalf. Tools: `list_auto_dms`, `save_auto_dm`, `set_auto_dm_status`.

## Availability

- Only in workspaces whose `features` in `get_capabilities` (`workspaces[].features`) include `comment_dm`. Elsewhere the tools answer “Auto DM is rolling out and isn't available in this workspace yet.”: tell the user it is coming and do not retry.
- Each plan has a monthly allowance of people answered per workspace: Starter 500, Personal 2,000, Pro 10,000, Business 20,000, Agency 30,000.
- The user needs Manage content in the brand, and the connection needs Manage content and the consent “Turn on automatic DMs”. Without the consent the tool says so: send the user to AI assistants → Manage access in Planner.

## Create one from a post

1. It needs an explicit request from the user that names the post, or their yes to your offer after creating a post for Instagram. Never create one on your own.
2. Agree the fields with the user. The essentials are the keyword or keywords (or any comment), the link people receive (`contentUrl`, a full https link) and whether to ask for their email. Everything else has the brand's saved defaults, or Planner's, in the automation's `language` (`en` or `es`).
3. State what will happen: “Whoever comments GUIDE on <post title> gets a DM with the link <url>; it asks for their email.” Then call `save_auto_dm` with `brandId`, `postId` and the fields. If the brand has more than one eligible account, pass `accountId` (from `list_auto_dms`, `accounts`).
4. Read the answer. `status`: `waiting` (starts by itself when the post is published through Planner), `active`, `paused`, or `needs-reconnect`. If `notice` says the account still needs Allow messages or to be reconnected, tell the user to do it in Planner, in the brand's Auto DM: nothing is sent until then.

### Fields

- `anyComment` (true: every comment starts it) or `keywords` (up to the listed words; matching ignores case and accents).
- `publicReply` and `publicReplies`: reply to the comment in public with one of these texts.
- `openingText` and `openingButton`: the first DM and its button.
- `gate`, `gateText`, `gateText2`, `gateButton`: ask the person to follow the account before the content (Instagram only).
- `contentText`, `contentButton`, `contentUrl`: the message with the link. Planner sends it through a short link to count clicks.
- `askEmail`, `emailText`: ask for the person's email after the content.
- `followup`, `followupText`, `followupWait` (minutes: 5, 15, 30, 60, 180 or 1380): one reminder to who did not tap.

To edit, pass the automation's `id` and only the fields that change; the rest is kept. Its post and account do not change.

## Pause, resume, delete

`set_auto_dm_status` with `action`: each needs an explicit request that names the automation's post.

- `pause` stops answering; `resume` answers from that moment on (comments made meanwhile are not answered).
- `delete` removes the automation and **deletes the emails it collected**. First read `results.emails` in `list_auto_dms` and tell the user how many emails will be deleted; if they want to keep them, they export them first in Planner (Export emails). Then call it with `emailsToDelete` set to that number: Planner refuses if the count changed.

## Results and privacy

`list_auto_dms` gives each automation's post, status and counts: comments, DMs sent, taps, new followers, link clicks, emails and follow-ups. Emails are only ever **counted** here: no tool returns an address, and you must never ask the user to paste them. The list of emails is exported in Planner by who manages the brand.

## What stays in Planner

Choosing an Instagram post that is not in Planner, Allow messages for the account, Export emails and the brand's default texts.
