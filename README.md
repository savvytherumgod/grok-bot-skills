# Grok Bot skills

Reusable [Grok Bot](https://x.ai) skill templates from two public helpers:

- [Road Trip Helper UK](https://x.ai/bot/muxtqxwtmT7yy-He0WNOK) — UK campervan and road-trip planning (also listed on [BotYard](https://www.botyard.cloud/bot/road-trip-helper-uk-e0wnok))
- [One Piece Card Helper](https://x.ai/bot/PARL-HhB3usy82WwV7ZHS) — identify One Piece cards, find live UK prices, and think through grading, with links to [BinderRadar](https://binderradar.com)

These are the skills those helpers use. They are written for Grok Bot, but the same idea works in any assistant that can follow a markdown skill file.

## What a Grok Bot skill is

A skill is a folder with a `SKILL.md` file. The file has a short name and description at the top, then the instructions the bot should follow when that kind of request comes in. Skills keep a public helper consistent: same checks, same links, same tone.

## How to reuse them

1. Copy the skill folder you want into your own Grok Bot's skills.
2. Read the `SKILL.md` and adjust names, links or rules to fit your bot.
3. Keep the frontmatter (`name` and `description`) accurate, so the bot knows when to use it.

You do not need every skill. For a first trip-planning bot, start with `road-trip-uk-getting-started` and `road-trip-uk-plan-a-trip`. For a card helper, start with `one-piece-getting-started` and `one-piece-identify-card`.

These templates do not include website source code or price data. The One Piece skills point at live BinderRadar pages (links include `?ref=onepiece-helper` so we can see traffic from the helper).

## Road Trip Helper UK

A public Grok Bot for UK van and road trips. The tagline is "Pitch before dark." It drafts a plan from a short brief (place, days, budget), with legal overnight stops, what's on, places to eat, and an honest fuel and budget breakdown. It does not book anything, and it does not invent sites, prices or events.

| Skill | What it covers |
| --- | --- |
| [road-trip-uk-getting-started](road-trip-helper-uk/road-trip-uk-getting-started/SKILL.md) | First message: what the helper does, what it needs, and what it will not do |
| [road-trip-uk-plan-a-trip](road-trip-helper-uk/road-trip-uk-plan-a-trip/SKILL.md) | Turn a brief into a checked UK campervan route |
| [road-trip-uk-budget](road-trip-helper-uk/road-trip-uk-budget/SKILL.md) | Fuel, pitches and meals, and whether the stated budget covers the trip |
| [road-trip-uk-overnight-spots](road-trip-helper-uk/road-trip-uk-overnight-spots/SKILL.md) | Legal UK overnight options (campsites, club sites, pub stops) |
| [road-trip-uk-places-to-eat](road-trip-helper-uk/road-trip-uk-places-to-eat/SKILL.md) | Places to eat per stop in cheap, mid and treat tiers |
| [road-trip-uk-whats-on](road-trip-helper-uk/road-trip-uk-whats-on/SKILL.md) | Real events, markets and openings for each stop |
| [road-trip-uk-outdoor-extras](road-trip-helper-uk/road-trip-uk-outdoor-extras/SKILL.md) | Walks, beaches, viewpoints, surf or skate, only when asked |

## One Piece Card Helper

A public Grok Bot from [BinderRadar](https://binderradar.com) that helps people identify One Piece cards, open the right live UK price page, and think through whether grading is worth it. It does not quote prices in the chat; it sends people to BinderRadar for current guide prices.

| Skill | What it covers |
| --- | --- |
| [one-piece-getting-started](one-piece-card-helper/one-piece-getting-started/SKILL.md) | First conversation: what the helper does and how to use it |
| [one-piece-identify-card](one-piece-card-helper/one-piece-identify-card/SKILL.md) | Identify a card from a photo or details, and explain rarity in plain words |
| [one-piece-prices](one-piece-card-helper/one-piece-prices/SKILL.md) | Send the right BinderRadar price or most-valuable page, without quoting a figure |
| [one-piece-grading-guide](one-piece-card-helper/one-piece-grading-guide/SKILL.md) | When grading might make sense, condition basics, and the grading calculator |

## Licence

MIT. See [LICENSE](LICENSE).

## Profile

More of my websites and public Grok Bots: [github.com/savvytherumgod](https://github.com/savvytherumgod).
