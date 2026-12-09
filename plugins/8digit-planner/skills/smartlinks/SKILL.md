---
name: smartlinks
description: Build, edit, publish and unpublish a brand's SmartLink, its link in bio page, in 8digit Planner: buttons, sections, post grids, galleries, videos, social icons and design. Use when asked for a link in bio, a links page or to change one.
---

# SmartLink: the brand's link in bio

> 8digit Planner plugin, version 3.5.0. When the connector offers `get_guide`, call it with `topic: "smartlinks"` first and follow what it returns: the guide is newer than this file and wins over it.

A SmartLink is one public page per brand (its link in bio), at the address `get_smartlink` returns in `publicUrl`. Everything on it is public once published. Tools: `get_smartlink`, `save_smartlink`, `publish_smartlink`, `unpublish_smartlink`.

## What the plan allows

- Creating and editing a page: every workspace with SmartLink.
- Publishing: Personal, Pro, Business and Agency (`canPublish`). On another plan, build the page as a draft and tell the user the plan that publishes it (`locks.publish`).
- Removing “Powered by 8digit Planner” (`branding: false`): Business and Agency (`canUnbrand`).
- The user needs Edit SmartLink in the brand, and the connection needs Manage content. Publishing, unpublishing and saving a page that is already published also need the connection's consent “Publish and unpublish SmartLink pages”; without it the tool says so: send the user to AI assistants → Manage access in Planner, never retry.

## Build or change a page

1. Call `get_smartlink` with the brand. It returns the whole page as the editor shows it (a draft from the brand's name until it is saved), `status` (`draft` or `published`), `publicUrl`, `updatedAt`, the brand's connected accounts in `socials` and what the plan allows.
2. Agree the content with the user before saving: the name (`title`, up to 60 characters), the bio (up to 160), the link name (`slug`: 3 to 30 lowercase letters, numbers or hyphens) and the blocks, in order. Ask for the real destinations; never invent links, offers or claims.
3. Call `save_smartlink` with the **whole page**: `slug`, `title`, `bio`, `design`, `branding`, `buttons`, `socials` and the `updatedAt` you read. Send back unchanged whatever the user did not ask to change, each row with its `id`; a row you leave out is removed. A stale `updatedAt` is refused: read again, keep the other changes and apply the user's.
4. Read the answer: it is the saved page. Give the user the Planner link to review it, and `publicUrl` only if it is published.

### Blocks (`buttons`, in the page's order)

- `{"kind":"link","title","url"}`: a button. Optional `layout` (`row`, `featured`, `tile`), `icon`, `active`, `startsAt`/`endsAt` (ISO date-times with offset: outside them the block is left out).
- `{"kind":"header","title"}` a section title; `{"kind":"divider"}` a line.
- `{"kind":"video","url"}`: a YouTube or Vimeo link, played on the page (up to 3).
- `{"kind":"gallery","layout":"grid"|"carousel","images":[…]}`: up to 12 images, each with an optional `url`.
- `{"kind":"grid","auto":true|false,"posts":[{"postId","url"}]}`: published posts of the brand, each opening its `url`. With `auto`, new published posts come in by themselves.
- Limits: 30 buttons, 50 rows, 30 posts across grids, 80 images.

### Images

The page keeps its own reduced copies; the Library original is never published and its permissions do not change.

- An image already on the page: send back its `imageId` exactly as `get_smartlink` gave it.
- A new or replaced image: send the Library file's `assetId` instead of `imageId` (find it with `list_media`; upload first if needed and wait until ready). This works on a link (`assetId`: its thumbnail or card picture), a gallery image (`assetId`), and in `design`: `background.assetId`, `profile.logoAssetId` (the page's own photo) and `profile.coverAssetId` (the banner).
- A grid post without `imageId` takes the published post's own picture.
- With `design.profile.avatar: "social"` and `profile.account` set to one of `socials[].accountId` that has `photo: true`, the page copies that account's photo.

### Design and socials

`design` is the editor's own document (preset, colors, background, font, buttons, profile, divider). Change only the fields the user asks about and send the rest back as read; invalid values are refused with the field's name. `socials` lists the accounts shown as icons: `{"accountId"}` for each one to show, with an optional custom `url`.

## Publish and unpublish

- Both need an explicit request from the user that names the brand's page. State the effect first: publishing makes the page public at `publicUrl`; unpublishing takes it down for everyone who has the link.
- The **first** publication is done in Planner, where the person accepts the SmartLink Terms: `publish_smartlink` answers with the link to that screen. Give it to the user. After that, `unpublish_smartlink` and `publish_smartlink` work from here.
- A page that is already published changes for the public the moment it is saved: before `save_smartlink` on a published page, say what will change and wait for a clear yes.
- Never publish in order to “preview”: the draft is reviewed in Planner.

## What stays in Planner

The first publication and its Terms, the page's Results, the Links tab (short links), choosing a link's preview picture from its destination, and turning a page back on after 8digit turned it off.
