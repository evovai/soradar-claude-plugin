---
name: find-creators
description: Turn a user's brief into a Soradar find_creators run and follow it to a ranked creator shortlist, including the pilot review only the user may answer. Use when the user wants to find, source, discover or shortlist influencers or creators for a campaign, a product, a niche or a market on TikTok, Instagram, RedNote, YouTube, LinkedIn, Lemon8, Facebook or X.
---

# Find creators

`find_creators` works like a researcher: it builds a pool of candidates, screens it, verifies
creators live and, by default, shows about ten of them for a keep-or-drop pilot before it scales.
It delivers, per platform, a ranked list with key public figures, a To confirm tab (creators with
one open question) and an Excluded tab with the reason for each. A run spends credits from the
connected Soradar account and takes minutes to hours.

## 1. Turn the brief into fields

`topic` is required: the brief in the user's own words, what kind of creators and for what.

Ask one question (one short message, not a form) when the brief does not say the niche or kind
of creator, or the market (where the creators or their audience are). Do not ask for what the
user already said, and do not ask about optional fields.

- `platforms`: 1 to 3 of `tiktok`, `instagram`, `xiaohongshu`, `youtube`, `linkedin`, `lemon8`,
  `facebook`, `x`. They must be given unless the account has saved default platforms. If the user
  named none, the `dryRun` below shows whether saved ones apply; if it is refused for missing
  platforms, ask which ones.
- `count`: creators per platform, one of 5, 10, 20, 30 or 50 (default 10). It is per platform,
  not in total, and no other number is accepted: when the user asks for another number (25, or
  "40 across two platforms"), say so and pick the nearest allowed value, or ask. It is a target:
  fewer real matches beat a padded list.
- `brand` and `product`: the brand, and the product or category.
- `creatorLocation`: where the creators live. `audienceLocation`: where their audience is. Keep
  the two apart.
- `languages`: up to 6, for example `["zh-Hant", "Cantonese"]`.
- `followersMin`, `followersMax`: the follower range.
- `medianViewsMin`: the least median views per post (a whole number), for example `10000`.
- `postsPerMonthMin`: the least posts per month (a number, so `0.5` is allowed), for example `4`
  for "about weekly".
- `activeWithinDays`: the last post must be at most this many days old (a whole number from 1
  to 365), for example `30`.
- `accountTypes`: which kinds of account may be on the main list: `on_camera` (on-camera
  creators, the default), `faceless`, `ai_compilation`, `brand_shop`, `media_news`,
  `professional`, `unknown`. Widen it only when the user accepts those kinds.
- `breadth`: `core` (the exact topic, the default), `adjacent` (the same audience, a nearby
  topic) or `broad` (an audience match only).
- `exclusions`: up to 10 rules in plain words, for example "no news commentary". Leave it out to
  use the account's saved rules; `[]` means none this time.
- `competitors`: up to 5 competing brands; a recent paid deal with one excludes the creator.
- `successCases`: up to 5 creators who worked well (handles or profile links), as seeds for
  lookalikes.
- `includePastDeliveries`: `true` lets creators an earlier run delivered to this account come back
  (default `false`).
- `pilot`: on by default. Turn it off only when the user asks to skip the review.
- `maxCredits`: an optional credit cap, one of the values the tool lists.
- `requestId`: optional; repeating it returns the same run. `waitSeconds` (0 to 20) only waits for
  the start to settle; the run itself takes far longer.

Use `medianViewsMin`, `postsPerMonthMin` and `activeWithinDays` for the hard requirements they
name: they are checked in code against each creator's live figures. A creator who breaks one is
Excluded with the reason, and one whose figure cannot be read goes to To confirm instead of
being guessed at. Fill them only from what the user said; never invent a threshold. Anything
else the fields do not cover (engagement rate, content format, tone) still goes plainly into
`topic`, for example "…; short-form tutorials, strong comment engagement". That steers the
search but is not enforced like the three fields, so say so. Never drop a requirement silently.

## 2. Show the estimate, then start

Unless the user has already agreed to spend, call `find_creators` with `dryRun: true` first. It
returns the estimate, the credit cap and which fields came from the account's saved settings, and
starts nothing. Show the estimate and those saved settings, and start only when the user agrees:
the same call without `dryRun`. A start always answers with a run id (`tr_…`) and the status
`running`. Starting the same brief again within a few minutes returns the same run.

## 3. Follow the run

Call `get_task_run` with the `runId` (`waitSeconds` up to 20). The run takes minutes to hours and
each answer says when to ask again (about two minutes): poll calmly at that pace, tell the user
it is working, and let them keep talking in between. Never start a second run for the same brief.

## 4. The pilot: status `needs_input`

When `get_task_run` returns the status `needs_input`, the run is waiting for the user's pilot
review. The result lists the creators it verified, each with why it fits and a ref.

- Soradar can show its own pilot card in the chat, where the user clicks keep or drop on the
  creators. Only when the result says the card is showing, or the user tells you it is, point
  them to it, let them answer there and wait: do not call `answer_task_pilot` yourself, then
  follow the run on with `get_task_run`. In every other case, show the creators in chat and ask
  which to keep or drop, and why.
- When you answer in chat, send only the user's own decision with `answer_task_pilot`: the `runId`, then `drop` as a list
  of `{"creator": "<handle or ref as shown>", "reason": "<a few words>"}` for the ones to remove,
  or `keep` as the only ones to keep (every other one is dropped), at most 12 names; `note` for
  anything to change before it scales, for example "avoid brand accounts". Naming nobody keeps
  them all.
- **Never answer the pilot on the user's behalf**, even when the choice looks obvious. If the
  user does not answer, leave it: the run keeps all of them and scales by itself at its deadline,
  which the result states. Tell the user that.
- Use the handles or refs exactly as the card shows them; a name that is not on the card answers
  nothing.
- `saveAsDefaults: true` only when the user asks to keep the drop reasons as rules for future
  runs.
- The answer's `state` is `answered`, `already` (the same answer was recorded before),
  `not_waiting` or `no_pilot`.
- Followers show "–" on the pilot card: unknown there, not zero. The delivered list carries them.

## 5. The delivered list

- Present each platform's main list as returned (rank, figures, as-of date), then To confirm with
  its open question, then Excluded with its reason. "–" is unknown, never zero.
- Say where a platform fell short of `count`, with the gaps the result states. Fewer real matches
  are expected; they are not a failure to hide.
- Credits used and the cap are in the result; pass them on.
- `get_task_data` with the run id gives a download link, valid for 24 hours, to everything the run
  fetched (profiles, posts and stats as JSON Lines, the shortlist as CSV) for code to load and
  keep working on. Call it again for a fresh link.
- `cancel_task_run` stops a run, only when the user asks. It stops at once, keeps the credits
  used, and returns what was found.
- `list_task_runs` with `task: "find"` lists earlier runs; read one with `get_task_run`.

## Sensitive traits

Never filter, rank or judge creators by race, ethnicity, skin colour, religion, sexual
orientation or health, and never infer these, or a person's age or gender, from an avatar, a
name or how someone looks. When the user asks for it ("only white creators", "no Muslim
creators", "creators who look healthy"), say plainly that Soradar does not do this: the rule is
not applied, and no stand-in for it (a name, a photo, a hashtag, a bio keyword) is used either.
Such a rule goes nowhere: not into `topic`, `exclusions`, `successCases`, a pilot `reason` or
`note`, and never saved with `saveAsDefaults`. Then carry on with the rest of the brief. The fields that describe the content and the market
stay fine: `languages`, `creatorLocation`, `audienceLocation`, `accountTypes`, follower and
activity limits, and a niche such as fitness or health content, which is a topic and not a
trait of the person.

## When something fails

The result carries Soradar's own sentence: pass it on as it is. A refused start charges nothing.
Fix a wrong field once (for example a `count` that is not allowed) and retry; otherwise do not
retry.

## Example

User: "Find 25 Hong Kong food creators on Instagram and TikTok for our oat milk launch. They
must post every week."

1. Say that `count` is per platform and only 5, 10, 20, 30 or 50, and propose 20 or 30 per
   platform.
2. `find_creators` with `{"topic": "Hong Kong food creators for an oat milk launch; must post at
   least weekly", "platforms": ["instagram", "tiktok"], "count": 20, "product": "oat milk",
   "creatorLocation": "Hong Kong", "postsPerMonthMin": 4, "dryRun": true}`; show the estimate.
3. On a yes, the same call without `dryRun`, then `get_task_run` with the run id.
4. At `needs_input`, the user answers on the pilot card when it is showing; otherwise show the
   pilot creators and send the user's keep or drop with `answer_task_pilot`.
5. Present the delivered list; offer `get_task_data` for the raw data.
