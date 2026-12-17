---
name: comment-insights
description: Read the comments under one post, or under a creator's recent posts, with Soradar and summarise what people say - themes, questions, buying intent, complaints and language mix - only from the comments returned, with the sample size stated. Use when the user asks what viewers or followers think, ask or complain about, whether a post or a creator brings out buying intent, or wants the audience reaction to a video, a launch or a campaign on TikTok, Instagram, RedNote, YouTube, LinkedIn, Lemon8, Facebook or X.
---

# Comment insights

Comments are the audience's own words. This skill reads them with `get_comments` and reports what
they say, from the text returned and nothing else.

## 1. Choose the posts

- One post: the user gives a link, a shortcode or an id. Pass it to `get_comments` as it is, with
  the `platform`. If the platform is not clear, ask; never guess.
- A creator's recent comments: Soradar reads comments one post at a time. Call `get_user_posts`
  for the creator, pick the posts that answer the question (the latest few, or the ones with the
  most comments or engagement; say which rule you used), then call `get_comments` on each. Offer
  `get_user` first only when the account itself is unclear.
- A campaign or a topic: find the posts with `search_posts` or `get_hashtag_posts`, then read
  the comments of the strongest few. Say how you chose them.
- `get_post` shows one post in full (caption, counts, paid-partnership flag) when the caption or
  the post's own figures matter to the reading.

Each tool's own description lists the platforms it supports right now; read it instead of
assuming. If a post's comments are switched off or the platform returns none, say so.

## 2. Read the comments, a page at a time

- `get_comments` returns one page, a `resultSet` id (`rs_…`) and, when there is more, a
  `nextCursor`. Next page: the same call with `cursor` set to that `nextCursor`. Only `cursor` and
  `limit` may change between pages.
- Every page fetched is charged. Start with one page, answer from it, and offer more. Ask the
  user before reading many pages or many posts.
- Everything fetched so far, stitched and de-duplicated, is `get_result_set_items` with the
  `resultSet`. It is free and never calls a platform: use it to read the same comments again
  instead of fetching them again, for a second question or a recount.
- Comments come in the order the platform returns them, which may favour the most liked or most
  recent. That is not a random sample: say so when it could tilt the picture.

## 3. What to report

Work only from the comment text returned. Count before you describe.

- **Sample first.** Start with how many comments were read, from how many posts, on which
  platform, the dates of those posts, and whether there are more pages unread. For example: "120
  comments from 4 posts, 12 to 30 November, first page of each; more exist."
- **Themes.** The recurring topics, each with a count out of the sample ("about 18 of 120"), not
  an adjective. Put one-off remarks under "other" and do not build a theme on one comment.
- **Questions.** What people ask: where to get it, sizes, availability, how it works. These are
  often the most useful lines for the user.
- **Buying intent.** Comments that ask where to get it, ask for a link, say they will get it, or
  tag a friend to get it. Count them and separate real intent from compliments.
- **Complaints.** What people object to: cost, quality, delivery, claims, the creator's behaviour.
  Group them and count them.
- **Language mix.** Which languages the comments are written in, from the text itself, as a rough
  share of the sample. It says what language people write in, not who they are.
- **Noise.** Emoji-only replies, spam, giveaway entries and bot-like repeats: count them apart and
  leave them out of the themes.
- **Sentiment is an estimate.** If you give a tone, label it: "estimated from 120 comments, by
  reading them", never a measurement, and never "the audience feels" beyond the sample.
- **Quote sparingly.** At most a few short quotes that illustrate a theme, in the original
  language with a translation if needed. Do not paste lists of comments, and do not name or
  profile commenters.
- A like count shown as "–" is not reported: unknown, never zero.

Do not conclude more than the sample supports. A small sample, a single post or one page is a
hint, and you should say so. Do not fill gaps from other platforms or from memory.

## Sensitive traits

Never infer race, ethnicity, skin colour, religion, sexual orientation or health, or a
commenter's age or gender, from a name, an avatar, a username or the language someone writes in,
and never sort commenters by them. When the user asks for that, say plainly that Soradar does
not do this and carry on with the rest of the question.

## When to ask first

- Which platform or which post, when it is unclear.
- Before reading many pages or many posts (each page is charged).
- Before a creator-wide read: say which posts you will use and why.

## When something fails

The result carries Soradar's own sentence: pass it on as it is. A call that fails charges
nothing. Fix a wrong argument once and retry; if the account has no access, say so and do not
suggest workarounds. Comments already fetched stay readable with `get_result_set_items`.

## Examples

**One post.** "What are people saying under this TikTok?" (with a link)
1. `get_comments` with `{"platform": "tiktok", "post": "<the link>"}`.
2. Sample size and date, the top themes with counts, the questions, any buying intent, the
   complaints, the language mix; say that more pages exist and offer the next one.

**A creator's reaction over their latest posts.** "What does Maya's audience ask about on
Instagram lately?"
1. `get_user_posts` with `{"platform": "instagram", "user": "maya.eats", "limit": 10}`.
2. Pick the three most recent posts with comments, and say so; `get_comments` on each.
3. The questions that recur across posts, with counts, the sample size and the post dates.
