---
name: reports
description: Write a report of a brand's social results for a period from 8digit Planner's figures: followers, each post's metrics, planned against published and next steps. Use when asked for a report, recap or analysis of performance.
---

# Reports: a brand's figures

> 8digit Planner plugin, version 3.5.0. When the connector offers `get_guide`, call it with `topic: "reports"` first and follow what it returns: the guide is newer than this file and wins over it.

Use this when the user asks for a report, a recap or an analysis of a brand's results over a period. It is part of Business and Agency. You build it from Planner's figures with `get_performance`; Planner does not send it anywhere.

## Before you start

- `get_performance` needs the connection's `read_performance` consent and the user's permission to see Performance in the brand. A refusal says which is missing: send the user to AI assistants → Manage access, or to the workspace Owner.
- Agree the brand, the period (`from` and `to`, `YYYY-MM-DD`, in the brand's time zone) and who will read it. A month or a week is the usual period; if the user wants a comparison, read the previous period of the same length too.

## Read

1. `get_performance` with `brandId`, `from` and `to`: each account's followers and, per published post, its figures per account.
2. `list_posts` for the same dates, to compare what was planned with what was published.
3. For a post worth a closer look, `get_performance` with its `postId`, and `get_post` for its caption and format.

## Write the report

- Start with three to five findings a person can act on, then the figures. Lead with what changed and why it matters, not with a table.
- Report every figure per account and network, with the date Planner last read it (`fetchedAt`). Never add YouTube's figures to totals with other networks', and never add up the Stories of a Story post: each has its own figures.
- Say which figures a network does not give instead of showing zeros, and never estimate a missing number.
- Name the best and the weakest posts with their titles and links, and say what they have in common (format, topic, day and time) only when the figures show it.
- Close with next steps the user can plan in Planner. Offer to draft those posts; create them only when asked.
- Keep the user's language. Deliver it in the conversation, or as a document the host can create if the user asks for one. Never email it or share it on their behalf.
