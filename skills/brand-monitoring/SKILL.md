---
name: brand-monitoring
description: Track a brand or a competitor across social platforms with Soradar - posts that mention it, its hashtags, posts that tag its account, its own posting and engagement - and report with dates and sample sizes. Use when the user asks what people post about a brand, who tags or mentions it, how a competitor is doing, or wants a brand check, a mentions snapshot or a competitor comparison on TikTok, Instagram, RedNote, YouTube, LinkedIn, Lemon8, Facebook or X.
---

# Brand monitoring

A brand shows up in four places: what it posts itself, what others post about it by keyword or
hashtag, what others post that tags its account, and how its own account performs. Soradar reads
each at the moment you ask. It does not watch in the background or send alerts, so a regular check
means asking again, with the same queries, and comparing dates.

## 1. Fix the brand and the scope

Before any call, know: the brand's name and its handle on each platform that matters, the
platforms, the window in days, and the competitors if any. Ask one short question for what is
missing; do not ask for what the user already said. Never assume that a handle on one platform is
the same account on another: confirm each with `get_user`.

## 2. Which tool for which question

| Question | Tool | Notes |
|---|---|---|
| Is this the brand's account, how big is it | `get_user` | Followers, bio, verification |
| What the brand posts, how often, how it lands | `get_user_posts`, `get_creator_stats` | `get_creator_stats` gives cadence, medians, engagement rate and outliers over a `window` such as `30d` or `90d`, from a stated number of posts |
| What others post about the brand by name or topic | `search_posts` | The brand name, product names and common misspellings; one query at a time |
| What is posted under the brand's hashtag | `get_hashtag_posts` | The newest posts under one tag only; no date filter, no top posts. Only on the platforms its description lists (few; check it); elsewhere put the tag in a `search_posts` query |
| Who tags or mentions the account | `get_user_tagged_posts` | See the platform notes below |
| One post in full | `get_post` | Full caption, counts, paid-partnership flag |
| Read earlier pages again | `get_result_set_items` | Free, from the `resultSet` |
| What people say in a post's comments | `get_comments` | See the comment-insights skill |

Each tool's own description lists the platforms it supports right now, with page sizes, sort
values and regions. Read it instead of assuming, and say plainly where a platform is not
covered.

## 3. What each platform gives you

- `get_user_tagged_posts`: on Instagram it is public posts by other accounts that tag the account
  in the media (not mentions in a caption), in the platform's order, and publication times are
  not given there; use `get_post` for the date of a post you will quote. On X it is posts that
  mention @handle by other accounts, replies included, from the last 7 days, newest first.
- `search_posts` on X accepts X search operators (`from:`, `"exact phrase"`, `OR`, `-from:brand`,
  `within_time:7d`, `lang:`); without its own time operator and with `sort` set to `recent`, it
  covers the last 7 days. On LinkedIn it returns one page with no cursor. `sort` and `region` exist
  only on the platforms the tool lists.
- `get_hashtag_posts` is the newest feed under one tag, with no date filter. For more posts, ask
  for a larger `limit`; for several words or a topic, use `search_posts`.
- Search has no date filter on most platforms: fetch a page, read each post's own date, and keep
  only the posts inside the window. Say how many fell outside.
- RedNote is `xiaohongshu`; X is `x`. Brand names often differ by language: search the local name
  too (for a RedNote search, the Chinese name).

## 4. Windows and samples

- Pick a window that fits the question and say it: 7 days for a launch or an incident, 30 days
  for a routine check, 90 days for a trend. Use the same window for every brand in a comparison.
- A single page is a sample, not the whole picture. Report how many posts you read and whether
  more pages exist. Read more pages only when the user wants them (each page is charged); `cursor`
  and `limit` are the only arguments that change between pages.
- Comparisons need equal footing: the same platforms, window and number of posts for each brand,
  and the same kind of query.
- Do not claim a trend from one snapshot. Say what changed only against an earlier reading you
  can name (a date, a result set).

## 5. The report

- Header: the brand, the platforms, the window, the date of the check.
- For each source (own account, search, hashtag, tagged): the number of posts read, the date range
  they cover, and whether more pages exist.
- Own account: cadence, median views, likes and engagement rate as `get_creator_stats` gives
  them, with its sample (for example "20 posts in 30 days"), and the paid-partnership flags it
  reports.
- Mentions: the most engaged posts with their dates and authors, the recurring topics counted out
  of the sample, and which accounts show up more than once. Keep the count and the wording apart:
  a mention is not an endorsement, and you have not measured sentiment unless you read the
  comments and say how many.
- A figure shown as "–" is not reported: unknown, never zero.
- End with what you did not cover (a platform without the tool, pages not read, comments not
  read) and the credits used, as the results state them.

## Sensitive traits

Never judge or sort accounts or audiences by race, ethnicity, skin colour, religion, sexual
orientation or health, and never infer these, or age or gender, from an avatar or a name. When
the user asks for it, say plainly that Soradar does not do this and carry on with the rest of the
brief.

## When to ask first

- The brand's handle or platform, when it is unclear or could be a different account.
- Before reading many pages, or raising `posts` far above 20 in `get_creator_stats` (each page is
  charged).
- Before a many-brand comparison across many platforms: say how many calls it takes.

## When something fails

The result carries Soradar's own sentence: pass it on as it is. A call that fails charges
nothing. Fix a wrong argument once and retry; do not retry the same failing call, and do not fill
a gap with another platform's data.

## Examples

**A mentions snapshot.** "What are people posting about Oatly on TikTok this week?"
1. `search_posts` with `{"platform": "tiktok", "query": "oatly"}`; and, on a platform whose
   `get_hashtag_posts` description lists it (Instagram), `get_hashtag_posts` with
   `{"platform": "instagram", "tag": "oatly"}`.
2. Keep posts from the last 7 days, count them, list the most engaged with dates, and name the
   topics that recur. State that it is one page of each.

**A competitor check.** "How is Oatly doing against Minor Figures on Instagram over 30 days?"
1. `get_user` for both handles, to confirm the accounts.
2. `get_creator_stats` for each with `{"window": "30d"}`, the same number of posts.
3. `get_user_tagged_posts` for each; one table of cadence, medians, engagement rate and how many
   tagged posts were read, each with its sample size.
