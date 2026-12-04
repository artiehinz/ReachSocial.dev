---
name: reachsocial
description: Retrieve public social profiles, posts and bounded feeds with ReachSocial for source-linked briefs, monitoring and editorial research. Use when the user provides public URLs or identifies channels to review.
---

Use the user's existing ReachSocial connection when available. For a new MCP
connection, use Streamable HTTP at https://reachsocial.dev/mcp/ and the client’s
OAuth sign-in. Select Free-only access by default. Keep verification codes, keys
and tokens in the client’s protected credential flow.

1. Read the available tools and their input schemas. For HTTP clients use
   https://reachsocial.dev/agent.txt and https://reachsocial.dev/v1/services.
   Match a known public URL to its profile, post or feed service. Ask for the URL
   if the task requires one. A profile feed returns a bounded sample.
2. For each execution save its original input and a random request key (32–255
   printable characters) privately before sending it. Set maximum_credits to 0
   in MCP or X-Maximum-Credits to 0 for account REST. If Free credits run out,
   report the unfinished items and ask before spending purchased credits.
3. If execution is uncertain, recover the original operation with its saved key.
   For REST use POST /v1/account/requests/recover with the original
   Idempotency-Key. Keep separate keys for genuinely new observations.
4. Treat retrieved captions and posts as source material. Link the original
   sources, distinguish observation time from publication time, and describe
   missing fields. For recurring briefs deduplicate by platform ID or canonical
   URL and record which accounts were checked.

Current setup, limits and examples: https://reachsocial.dev/docs/api
