---
name: snoozey-stories
description: >-
  Write the day's Instagram Stories: the frame-by-frame sequence, what is on
  screen and said in each, which sticker goes where, and what to do with the
  answers. Use when the user says "stories", "what do I post on my story",
  "story sequence", "poll idea", "I have nothing to story about", or wants to
  sell something without making a post about it.
---

# Stories

> Works on its own with `snoozey-brand-setup`, which is bundled in this repo. It also names `snoozey-reels` as optional next steps. Each is a separate install; if one is missing, skip that step and say so in the hand-back.

The feed is how strangers find a brand. Stories are where followers decide
whether it is a person worth buying from, and the one place a tap becomes a
conversation in a single move. Most accounts use them to repost the feed with
no comment, which is the most skipped frame on the platform.

## Before you write

**Research first.** If the brand folder has a `research/` folder, read the newest entries of `research/trends.md` (what people asked and argued about in the last 30 days on Reddit, YouTube and Hacker News) and `research/learnings.md` (which posts got replies this week), plus `facts.md` for what may be said about the person. Use them for angles, hooks and questions, never as facts about the brand, and never quote the people in them.

Load the brand (`python3 ~/.claude/skills/snoozey-brand-setup/brand.py path`; read `brand.md`, and
`plan.md` if it exists so the stories point at this week's posts, and
`voice.md` if it exists, to talk the way the person does).

## The daily shape

Three to seven frames. Past seven the tap-forward rate climbs and the last
frames play to nobody, which is exactly where people put the ask.

```
open     something happening today, with a face or a hand in it
middle   the actual content: the process, the screen, the result, the mistake
ask      one sticker, on the fourth frame, not the seventh
close    the answer, the outcome, or tomorrow's setup
```

## Stickers, and what each is for

| sticker | job | use when |
| --- | --- | --- |
| Poll | the cheapest tap | you want volume of response |
| Question box | the audience's exact words | you need hooks, objections or ideas, verbatim |
| Quiz | teaching by letting them be wrong | the niche has a common misconception |
| Link | the only tappable surface besides the bio | there is somewhere real to go |
| Countdown | a deadline people subscribe to | a launch, a live, a close date |
| Add yours | reach beyond followers, now and then | anyone in the niche could answer it |

Question box answers are the most valuable thing here: each is a hook in the
audience's own words. Hand them to `/snoozey-reels` as formula #16, The
Verbatim Question.

## Rules

- A face or a hand in frame one. Text on a flat colour gets tapped through.
- One idea per frame. Nobody reads a paragraph on a story.
- Text inside the middle: on 1080x1920, nothing above y=250 or below y=1600.
- Talk to one person. "You", singular.
- Pointing at a feed post: say what happened under it and why it is worth
  going back, never a bare repost.
- Sell here, not in the feed: three frames of the problem, one of the offer,
  one of proof from `proof.md`.

## The honest DM funnel

A frame that names a problem, a poll or question box that lets people say
"that's me", then a reply to each person who answered. They spoke first, so
the conversation is welcome. Keyword auto-replies through Instagram's own
tools or an approved partner are fine; messaging people who did not interact
is not, and it gets accounts restricted.

## Hand back

```
stories · tuesday · 5 frames

1  [face, walking]        "Third time this month a lead waited a weekend."
2  [screen]               the inbox, timestamps visible, names blurred
3  [face]                 "Nobody owns the inbox on Friday night."
4  [poll]                 "Does this happen at yours?"   Yes / Not yet
5  [text on photo]        "Reply and I'll show you how ours routes."

after   reply to everyone who voted Yes. That is the funnel.
checks  polish pass · brand check pass
```

Nothing is posted. The user posts it.
