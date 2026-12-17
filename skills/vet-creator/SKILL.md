---
name: vet-creator
description: Vet one creator or influencer for a brand partnership with Soradar's vet_creator tool, follow the run and report the scorecard honestly. Use when the user asks whether a creator is a good fit, brand-safe or worth working with, wants a creator checked before a deal or a campaign, or asks for a scorecard on one account on TikTok, Instagram, RedNote, YouTube, LinkedIn, Lemon8, Facebook or X.
---

# Vet a creator

`vet_creator` checks one creator from public data and returns a scorecard: reach, engagement,
posting consistency, sponsored-post and brand history, risk signals, and a verdict of Fit,
Conditional or Pass with the reasons behind it.

## Before you start one

- A vet starts a run that spends credits from the connected Soradar account. Unless the user
  has clearly asked for the vet, say what you are about to do first.
- When the user asks what it would cost, or has not agreed to spend yet, call `vet_creator` with
  `dryRun: true`. That returns only the estimate and the credit cap; it starts nothing and charges
  nothing. Show the estimate and start the vet only when the user says go.
- You need the creator and, unless you have a profile link, the platform. If either is unclear,
  ask.

## Arguments

- `creator` (required): a handle (for example `@maya.eats`), a user id or a profile link.
- `platform`: `tiktok`, `instagram`, `xiaohongshu`, `youtube`, `linkedin`, `lemon8`, `facebook`
  or `x`. Leave it out when `creator` is a profile link.
- `depth`: `quick` (the default, about a minute) or `deep` (also reads comments, a follower
  sample, news and the creator's other accounts; several minutes, and more credits). Use `deep`
  when the user wants the fuller check. Offer no other depth.
- `brief`: what the fit is judged against. Fill only what the user said:
  - `brand`: the brand the creator would work with;
  - `category`: the product category, for example "oat milk";
  - `goal`: `awareness`, `engagement` or `conversion`;
  - `market`: the target market, for example "Singapore";
  - `competitors`: up to 5 competing brands (a paid deal with one is flagged);
  - `redlines`: what the brand will not accept.
  Without a brief, the fit to a brand is reported as unknown, never guessed.
- `maxCredits`: an optional credit cap, one of the values the tool lists. Leave it out for the
  default that fits the depth and platform.
- `dryRun`: `true` returns only the estimate.
- `requestId`: optional. Repeating a request id returns the same run instead of starting another.

## Following the run

- A Quick vet usually returns the scorecard in the same call. When the result says the run is
  still going, it gives a run id (`tr_…`) and how long to wait. Tell the user it is still
  working, then call `get_task_run` with that `runId`; `waitSeconds` (up to 20) waits inside the
  call. Ask again calmly at the interval the result suggests.
- Never start a second vet of the same creator while one is running. Starting the same vet again
  within a few minutes returns the same run (marked as a duplicate), not a new charge.
- `cancel_task_run` stops a run, only when the user asks. Credits already used are kept, and what
  the run found before it stopped is returned.
- `list_task_runs` with `task: "vet"` lists this account's earlier vets, newest first (`limit` up
  to 50, `cursor` for the next page); read one with `get_task_run`.
- `get_task_data` with the run id gives a download link, valid for 24 hours, to everything the run
  fetched (profiles, posts, comments and stats as JSON Lines, the scorecard as CSV) for code to
  load and keep working on. Call it again for a fresh link.

## Reading the scorecard honestly

- Report the verdict, its reasons and the key numbers as the result gives them, with the credits
  the run used. Do not add a score or a verdict of your own on top.
- "not reported" means unknown. Say unknown; never write 0 and never fill it in from elsewhere.
- Anything marked as an estimate (comment sentiment, the kind of follower accounts, an audience's
  gender, age band, region or language) is a labelled guess with a confidence, a sample and a
  method. Keep the label when you repeat it, for example "estimated, medium confidence, from 42
  comments", and never present it as a measurement.
- Pass on the result's list of what a vet cannot detect and its caveats when they bear on the
  decision.
- A run that stopped early (capped, cancelled, or failed after some work) comes back with
  `partial: true` and the sections it did finish: say which parts are missing.

## Sensitive traits

Never judge a creator by race, ethnicity, skin colour, religion, sexual orientation or health,
and never infer these, or age or gender, from an avatar, a name or appearance. When the user
asks for that kind of judgement, say plainly that Soradar does not do this, leave it out of the
verdict (and out of `redlines` and the rest of the `brief`), and continue with the rest of the
request. This is about the creator as a person. The
scorecard's own audience estimates (gender, age band, region, language of the audience) stay as
labelled estimates exactly as the result gives them: report them with their confidence and
sample, and never add a guess of your own from profile pictures or names.

## When to ask first

- Before starting a vet, unless the user clearly asked for it (it spends credits).
- When `deep` would answer the question better than `quick` but the user has not asked for it.
- When the creator or the platform is ambiguous.

## When something fails

The result carries Soradar's own sentence: pass it on as it is. A refusal charges nothing.
Fix a wrong argument once and retry; otherwise do not retry, and do not start the vet on a
different account instead.

## Examples

**A quick vet with a brief.** "Run a quick vet of @nike on TikTok for a sportswear partnership."
1. `vet_creator` with `{"creator": "nike", "platform": "tiktok", "depth": "quick", "brief": {"category": "sportswear"}}`.
2. If the result says it is still running, `get_task_run` with `{"runId": "<the id returned>", "waitSeconds": 20}`.
3. The verdict and reasons, the key numbers, anything not reported, and the credits used.

**The cost first.** "What would a deep vet of this YouTube channel cost?" (with a channel link)
1. `vet_creator` with `{"creator": "<the link>", "depth": "deep", "dryRun": true}`.
2. Show the estimate and the cap; start the same call without `dryRun` only when the user agrees.
