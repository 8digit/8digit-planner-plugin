---
name: captions
description: Adapt one main caption to each social network a post goes to (Instagram, Facebook, Threads, TikTok, YouTube, X, LinkedIn, Bluesky, Pinterest) with 8digit Planner's current rules, and save each version on the post. Use when asked to adapt, tailor or rewrite a caption per network.
---

# Adapt a caption to each network

> 8digit Planner plugin, version 3.5.0. When the connector offers `get_guide`, call it with `topic: "captions"` first and follow what it returns: the guide is newer than this file and wins over it.

Use this when the user asks to adapt, rewrite or tailor one main caption for the networks a post goes to. You write every version yourself, in the conversation: nothing here calls Planner's own Adapt and nothing is spent from the plan's captions.

## Steps

1. Establish the main caption and the networks. For a post in Planner, read it with `get_post`; its accounts (`autopublish`, or `list_social_accounts` for the brand) say which networks it goes to. If the user names no networks, ask or use the brand's connected ones.
2. Where the workspace has Caption Style, read the brand's guide with `get_caption_style` and follow it: its voice comes before your own taste.
3. Write one version per network following the rules below. Keep the main caption's language, facts, offers, names, prices, dates and links exactly: never invent claims, hashtags the brand would not use, or mentions of accounts you have not been given.
4. Show every version in the conversation, each under its network's name, with its character count where the network has a limit.
5. Save them only when the user asks, and only where the workspace has captions for each network (`create_post` and `update_post` list `captions` in that workspace): send `captions` with the networks that change and leave the others out. Where it is not available, the versions stay in the conversation for the user to copy; say that plainly, and never paste several networks' versions into the one caption.
6. Changing a post's caption or its `captions` creates a new version and needs a new approval. Say so before saving over an approved post. For X, `x: {characters, limit}` in `get_post` is how X counts the text; past the limit, shorten that version.

## Planner's rules for adapting

The rules for each network change in Planner and are not copied here: read them with `get_guide` (`topic: "captions"`) every time before you adapt. Without that tool, ask the user to connect or update the 8digit Planner connector.

