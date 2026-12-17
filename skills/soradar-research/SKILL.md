---
name: soradar-research
description: Look up live public social media data with the Soradar tools (creator profiles, recent posts, one post in full, comments, keyword and hashtag search, followers and following, engagement stats) on TikTok, Instagram, RedNote (Xiaohongshu), YouTube, LinkedIn, Lemon8, Facebook and X. Use when the user asks about a creator, an account, a post, a trend, a hashtag or a competitor on these platforms, or wants figures such as followers, views, likes or engagement rate.
---

# Research public social media with Soradar

Soradar returns live, public social media data from TikTok, Instagram, RedNote (Xiaohongshu),
YouTube, LinkedIn, Lemon8, Facebook and X (formerly Twitter), in one shape across all eight.
For any fact a tool can look up (followers, post dates, views, likes, comments), call the tool
first and answer from what it returned; never write a figure from memory.

## What Soradar does not do

- Lookups only read public data. Nothing is ever posted, liked, followed, edited or deleted on
  any platform, and private accounts, direct messages and the user's own inbox are out of reach.
  The one thing a list lookup writes is to the connected Soradar account: it saves the pages it
  fetched there as a result set, so they can be read again for free.
  When the user asks for any of that, say so and call no tool.
- Soradar is not affiliated with, endorsed by or sponsored by these platforms.

## Sensitive traits

Never filter, rank or judge creators or audiences by race, ethnicity, skin colour, religion,
sexual orientation or health, and never infer these, or a person's age or gender, from an
avatar, a name or how someone looks. When the user asks, say plainly that Soradar does not do
this and continue with the rest of the question. Figures a platform itself reports about an
audience stay as reported, with their label.

## Which tool for what

| The user wants | Tool |
|---|---|
| Who a creator is: followers, bio, verification, links, a public contact | `get_user` |
| A creator's recent posts | `get_user_posts` |
| Posts by other accounts that tag an Instagram account; posts on X that mention @handle (last 7 days) | `get_user_tagged_posts` |
| The accounts a creator follows | `get_user_following` |
| A creator's followers | `get_user_followers` |
| One post in full: complete caption, hashtags, media, counts, paid-partnership flag | `get_post` |
| The comments on a post, what viewers ask | `get_comments` |
| Posts about a keyword or hashtag | `search_posts` |
| Creators by niche, name or brand | `search_users` |
| The newest posts under one hashtag | `get_hashtag_posts` |
| How a creator performs over a window: cadence, medians, engagement rate, outliers, sponsored vs organic, risk flags | `get_creator_stats` |
| Everything already fetched for a paged query, again | `get_result_set_items` (free) |
| Whether one creator fits a brand partnership | `vet_creator` (see the vet-creator skill) |
| A shortlist of creators for a brief | `find_creators` (see the find-creators skill) |

Not every tool covers every platform. Each tool's own description lists the platforms, page
sizes, sort values and regions it supports right now: read it instead of assuming.

- `get_user_followers` on Instagram is a sample: one page of up to about 50 followers, mostly
  the same on every call. It is never the full list and never a follower count (the count is
  on `get_user`). On TikTok, Lemon8 and X, followers and following are full lists, paged.
- On LinkedIn, `search_posts` and `search_users` return one page with no cursor. `search_users`
  there finds people only (no companies) and charges one flat amount per search whatever comes
  back, so run one well-phrased query, not several variations.
- X has no `search_users`. On X, `search_posts` accepts X search operators: `from:nasa`,
  `@brand -from:brand`, `"exact phrase"`, `OR`, `within_time:7d`, `min_faves:100`,
  `filter:videos`, `-filter:replies`, `lang:en`. With `sort` set to `recent` it covers the last
  7 days unless the query carries its own time operator.
- `get_hashtag_posts` is the newest feed under one hashtag only (no top posts, no date filter, no
  sort) and returns one set with no cursor: for more posts, ask for a larger `limit`. Pass the
  tag alone; for several words or a topic, use `search_posts`.

## Arguments

- `platform`: one of `tiktok`, `instagram`, `xiaohongshu`, `youtube`, `linkedin`, `lemon8`,
  `facebook`, `x`. RedNote is `xiaohongshu`; X is `x`, not `twitter`. If the user did not say
  which platform, ask; never guess, because another platform is a different account.
- `user`: a handle (for example `khaby.lame`), a user id or a profile link. Pass a link as it is;
  do not take it apart.
- `post`: a post id, a shortcode or a post link.
- `query` (`search_posts`, `search_users`): keywords or a hashtag as a person would type them,
  up to 200 characters.
- `tag` (`get_hashtag_posts`): one hashtag, with or without the `#`.
- `limit`: items per page, up to the platform's cap (the tool says it). For `get_user_following`
  and `get_user_followers`, leave it unset: every page served is charged, so a smaller page
  costs more per account.
- `sort` and `region` (`search_posts`): only on the platforms the tool lists; leave them out
  elsewhere.
- `get_creator_stats`: `window` in days, like `7d`, `30d` (the default) or `90d`; `posts`, the
  number of posts to analyse (default 20, at most 100, lower on some platforms). Above 20 it reads
  more pages and charges each one, so keep the default unless the user wants a bigger sample,
  for example a wide window like `365d` for a creator's brand-deal history.
- `get_result_set_items`: `result_set` (the `rs_…` id a list tool returned), and optionally
  `from` and `to` (pages), `offset`, `limit` (1 to 500, default 100).

## Paging

List tools (`get_user_posts`, `get_user_tagged_posts`, `get_user_following`,
`get_user_followers`, `get_comments`, `search_posts`, `search_users`, `get_hashtag_posts`) return
one page, a `resultSet` id (`rs_…`) and, when there is more, a `nextCursor`. The pages they fetch
are saved to the connected Soradar account under that `resultSet`.

- Next page: call the same tool with the same arguments and `cursor` set to the `nextCursor` it
  returned. Only `cursor` and `limit` may change between pages.
- Everything fetched so far, stitched and de-duplicated: `get_result_set_items` with the
  `resultSet`. It never calls a platform and is free.
- Do not page far ahead on your own. Answer from the first page and offer the next one.
- LinkedIn search and `get_hashtag_posts` have no next page and return no `nextCursor`.

## Reading results

Each result is text written for you, plus the same records as structured fields.

- Every result states the credits it charged, from the connected Soradar account. Pass that on
  when the user asks about cost. A call that fails charges nothing.
- "–" in a table means the platform did not report that figure: unknown, never zero. Never
  count it as 0 or average it in.
- Search results are summaries, and the platform may cut captions; use `get_post` for one post in
  full.
- `get_creator_stats` reports medians over a stated sample (for example 20 posts in 30 days).
  Quote the sample size, and say the conclusion is shaky when the sample is small.
- Name the posts or accounts a conclusion rests on. When an account is not found, say so; do not
  substitute a similar one.

## When to ask first

Lookups only read public data and never post anything. Ask the user before:

- a call when the platform or the account is unclear;
- reading many pages, or raising `posts` far above 20 (each page is charged);
- `vet_creator` or `find_creators`, which start runs that spend credits (see their skills).

## When something fails

- Sign-in needed or the connection expired: ask the user to reconnect Soradar (see below).
- The account has no access to these tools, or not enough credits: say so plainly. Do not retry
  and do not suggest workarounds. Results already fetched stay readable with
  `get_result_set_items`.
- A wrong argument (a platform the tool does not cover, `limit` too high, a bad `window`): the
  error says what to fix. Fix it and retry once.
- Account or post not found: check the spelling, the platform and the link, then ask the user.
- A platform temporarily unavailable: say that platform returned nothing this time. Never fill
  in with another platform's data.
- Never retry the same failing call over and over.

## Connecting and disconnecting

This plugin uses the Soradar connector at `https://mcp.soradar.app/mcp`. If the Soradar tools are
missing, ask the user to connect it under Connectors on this plugin's page (or in Settings →
Connectors) and sign in with their Soradar account; nothing else needs setting up. To disconnect,
remove the connector in Claude, or on the Connect AI apps page in the Soradar account.

## Examples

**A creator and their recent posts.** "Show the latest posts from Nike on TikTok."
1. `get_user` with `{"platform": "tiktok", "user": "nike"}` to confirm the account.
2. `get_user_posts` with `{"platform": "tiktok", "user": "nike", "limit": 10}`.
3. A table of date, caption, views and likes, then the credits charged; offer the next page.

**A RedNote topic.** "What do people complain about in RedNote posts about sunscreen?"
1. `search_posts` with `{"platform": "xiaohongshu", "query": "防晒"}`.
2. `get_post` on the posts with the most engagement, and `get_comments` where the complaints are.
3. The recurring complaints, each with the posts it comes from.

**Two creators compared.** "Compare Nike and Adidas on TikTok over the last 30 days."
1. `get_creator_stats` with `{"platform": "tiktok", "user": "nike", "window": "30d"}`, then the
   same for `adidas`.
2. One table of median views, likes, engagement rate and posting cadence, with each sample size.
