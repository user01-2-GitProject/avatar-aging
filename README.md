# Avatar Aging

An avatar that lives a life: it ages in real time (default **1 day = 1
year**), through pre-drawn life stages and milestone animations, and at the
end of its lifespan it doesn't die — it graduates, joins a permanent
ancestors gallery, and a new avatar arrives carrying one inheritance.

The whole system is a set of prompts in one JSON plus a birthdate. No
engine, no cron, no code dependency. If it has a face and can read a JSON,
it can grow old.

## Files

- `SKILL.md` — the full rules, tight version. Read this first.
- `avatar-template.json` — blank package for a custom character.
- `docs/` — the long-form guides:
  - `USAGE.md` — install, read the age, render, milestones, turnover
  - `INTEGRATIONS.md` — where this could plug into our own projects
  - `USE-CASES.md` — how popular apps could use it
  - `KEYFRAMES.md` — how milestone animation is specified at 80s cel quality
- `presets/` — locked, ready-made characters:
  - `pip-the-kid.json` — Pip, the people default (starts at 5, lives to 100)
  - `caterpillar.json` — Marmalade, caterpillar to butterfly in ~2 weeks
  - `flower.json` — Poppy, seed to bloom to seed in ~3 weeks
  - `moon.json` — Luna, the moon's phases as a lifecycle

## Use it

1. Copy a preset (or fill in the template) as the avatar's `avatar.json`.
2. Set `state.born` to today's date. It never moves again.
3. Age = `start_age` + days since `born` ÷ `rate.days_per_year`. Display the
   portrait for the computed stage; play the milestone animation when the
   age crosses one.
4. Daily novelty comes from the `daily_clothes_prompt` — already tested
   wording lives in the JSON; don't improvise per day.
5. At `lifespan`, wait for the user's next visit, play the graduation, file
   the portrait in the ancestors gallery, and start generation +1 at the
   start age with the preset's inheritance.

Presets are locked on purpose: the art is pre-drawn to fixed ages, and every
install runs the same life. Custom lives are new presets, not edited ones.
