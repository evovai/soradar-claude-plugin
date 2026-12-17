# Soradar for Claude

Soradar is social media analytics for marketing teams, inside Claude: how an account performs, how
a brand compares with its competitors, what people post about a brand, and what the comments under
its posts say. Every answer comes with its dates and sample sizes.

It reads live public data across eight platforms (TikTok, Instagram, RedNote (Xiaohongshu),
YouTube, LinkedIn, Lemon8, Facebook and X), in one shape on every platform, so an account on one is
read the same way as an account on another.

This plugin pairs the Soradar connector (the remote MCP server at `https://mcp.soradar.app/mcp`)
with three skills that teach Claude how to use it well, and three slash commands:

- **soradar-research**: everyday lookups. Which tool answers which question, paging through long
  lists, re-reading pages already fetched at no cost, and reporting unknown figures as unknown.
- **comment-insights**: reading the comments under a post, or under an account's recent posts, and
  summarising themes, questions, buying intent, complaints and language mix from the returned text
  only, with the sample size stated.
- **brand-monitoring**: tracking a brand or a competitor across platforms (keyword and hashtag
  posts, posts that tag its account, its own posting and engagement), reported with dates and
  sample sizes.

## Slash commands

In Claude Code and Cowork, type the command and what it is about. In chat, the same files load as
skills that Claude applies when the request fits.

- `/soradar:analyze [account] [platform] [window]`: how one account performs: cadence, medians,
  engagement rate, its strongest posts and what they share.
- `/soradar:compare [first] [second] [platform] [window]`: a brand and its competitors, or any two
  or more accounts, benchmarked on the same window.
- `/soradar:monitor [brand] [platforms] [window]`: a brand or a competitor across platforms, from
  its own posts to what others post about it.

The skills and commands describe accounts and their content. They give no verdict on the person
behind an account, and never filter, rank or judge anyone by race, ethnicity, skin colour,
religion, sexual orientation or health, or guess age or gender from a picture or a name.

## Install

Add Soradar from the plugin directory in Claude, then connect the Soradar connector on the plugin's
page under Connectors and sign in with your Soradar account. In Claude Code the plugin connects
to the same server; run `/mcp` to sign in.

You need an existing Soradar account with MCP access. Sign-in uses OAuth: you approve the
connection on a Soradar page, and no API key is stored in this plugin.

## What it can do

The skills use the connector's lookup tools (`get_user`, `get_user_posts`, `get_user_tagged_posts`,
`get_user_following`, `get_user_followers`, `get_post`, `get_comments`, `search_posts`,
`search_users`, `get_hashtag_posts`, `get_creator_stats`, `get_result_set_items`). The connector has
further tools of its own, described at https://soradar.app/mcp. Lookups spend
credits from the connected Soradar account, and every result states what it used; reading saved
results is free.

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
