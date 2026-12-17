# Soradar for Claude

Soradar gives Claude live, public social media data from TikTok, Instagram, RedNote (Xiaohongshu),
YouTube, LinkedIn, Lemon8, Facebook and X: creator profiles, recent posts, single posts, comments,
keyword and hashtag search, followers, and engagement stats, all in one shape across platforms.

This plugin pairs the Soradar connector (the remote MCP server at `https://mcp.soradar.app/mcp`)
with five skills that teach Claude how to use it well, and four slash commands:

- **soradar-research**: everyday lookups. Which tool answers which question, paging through long
  lists, re-reading pages already fetched at no cost, and reporting unknown figures as unknown.
- **vet-creator**: vetting one creator for a brand partnership, from a cost estimate to a scorecard
  with a Fit, Conditional or Pass verdict, keeping every estimate labelled as one.
- **find-creators**: turning a brief into a creator search, following it, and asking you to keep or
  drop the first creators it shows before it scales. Claude never answers that review for you.
- **comment-insights**: reading the comments under a post, or under a creator's recent posts, and
  summarising themes, questions, buying intent, complaints and language mix from the returned text
  only, with the sample size stated.
- **brand-monitoring**: tracking a brand or a competitor across platforms (keyword and hashtag
  posts, posts that tag its account, its own posting and engagement), reported with dates and
  sample sizes.

## Slash commands

In Claude Code and Cowork, type the command and what it is about. In chat, the same files load as
skills that Claude applies when the request fits.

- `/soradar:vet [creator] [platform] [quick|deep]`: vet one creator for a brand partnership.
- `/soradar:find [brief] [platforms]`: find creators for a brief and follow the run.
- `/soradar:report [creator or brand] [platform] [window]`: a report with dates and sample sizes.
- `/soradar:compare [first] [second] [platform] [window]`: two or more accounts side by side.

The skills and commands never filter, rank or judge creators by race, ethnicity, skin colour,
religion, sexual orientation or health, and never guess age or gender from a picture or a name.

## Install

Add Soradar from the plugin directory in Claude, then connect the Soradar connector on the plugin's
page under Connectors and sign in with your Soradar account. In Claude Code the plugin connects
to the same server; run `/mcp` to sign in.

You need an existing Soradar account with MCP access. Sign-in uses OAuth: you approve the
connection on a Soradar page, and no API key is stored in this plugin.

## What it can do

The connector's tools look up public data (`get_user`, `get_user_posts`, `get_user_tagged_posts`,
`get_user_following`, `get_user_followers`, `get_post`, `get_comments`, `search_posts`,
`search_users`, `get_hashtag_posts`, `get_creator_stats`, `get_result_set_items`) and run creator
tasks (`vet_creator`, `find_creators`, `answer_task_pilot`, `get_task_run`, `cancel_task_run`,
`list_task_runs`, `get_task_data`). Lookups and tasks spend credits from the connected Soradar
account, and every result states what it used; reading saved results is free.

## Data and privacy

The plugin itself runs no code and stores nothing. When Claude uses a Soradar tool, the tool's
arguments (for example a platform, a handle or a search phrase) are sent to Soradar at
`https://mcp.soradar.app/mcp`, which looks up publicly available data and returns it. Soradar
records each call (tool, platform, account, usage) for billing, abuse prevention and support, and
saves the pages a list lookup fetched to your account so they can be read again. Soradar never
posts, edits or deletes anything on any platform and cannot reach private accounts or messages.
It is not affiliated with, endorsed by or sponsored by these platforms.

- Privacy policy: https://soradar.app/privacy
- Terms of service: https://soradar.app/terms

## Support

Email support@soradar.app, or see https://soradar.app/mcp. To disconnect, remove the connector in
Claude, or on the Connect AI apps page in your Soradar account.

## For maintainers

This repository is generated: the skills and these files are built from the Soradar monorepo
(`apps/mcp/plugins`) and pushed here on each release, one commit and one `v<version>` tag per
release. Do not edit it by hand; changes here are overwritten.

The layout follows Anthropic's plugin docs (read 2026-12-17): the manifest at
`.claude-plugin/plugin.json` and a remote HTTP server in `.mcp.json`
(https://claude.com/docs/plugins/build.md), the directory's README and license rules
(https://claude.com/docs/plugins/pre-submission-checklist.md), and the manifest fields
(https://code.claude.com/docs/en/plugins/manifest-reference). The plugin's files are MIT licensed
(see `LICENSE`); the Soradar service is governed by its terms.
