# Using Avatar Aging

> **Earlier design reference.** This document describes the original prototype. For the current draft, start with [SKILL.md](../SKILL.md) and its linked references. The earlier ages, milestones, and turnover rules are not instructions for the current skill.

A practical guide to installing, reading, and living with an aging avatar.
The rules are in `SKILL.md`; this doc is the how-to.

## The model in one paragraph

An avatar is **one JSON file plus a birthdate**. The JSON holds prompts (who
the character is, how they age, what each stage looks like, the milestones,
the daily-clothes master prompt); the birthdate is the only mutable state.
Age is always computed from the birthdate, never stored. Whatever displays
the avatar just needs to read the JSON and do arithmetic.

## Install

1. Copy a preset (or fill in `avatar-template.json`) to `avatar.json`:

   ```sh
   cp presets/pip-the-kid.json avatar.json
   ```

2. Set the birth record. `born` is an ISO date and **never moves**:

   ```json
   "state": { "born": "2026-12-07", "generation": 1, "inheritance": "The red cap" }
   ```

3. Keep one `avatar.json` per avatar. If several surfaces show it (app, bot,
   agent), they all read the same file - never keep a second copy of the
   state.

Presets are locked: start age, rate, lifespan, stages, and milestone ages
are properties of the pre-drawn art, not user settings. A custom life means
a new preset built from the template - not edits to a locked one.

## Reading the age

```
days_alive = today - state.born          # whole days, local calendar
age        = start_age + days_alive / rate.days_per_year
```

- Default rate is `days_per_year: 1` - one real day is one avatar year.
- Age is a float for milestone checks; display the stage that contains it.
- The birthdate never moves. Resetting it is a rebirth: deliberate,
  user-visible, announced. Never a side effect of a bug or a re-install.

## Showing the portrait

1. Find the stage whose `min_age <= age <= max_age` in `stages[]`.
2. Render the stage prompt with the daily-clothes master prompt:

   ```
   Portrait of {character.name}, age {age} ({stage.label}).
   Identity anchors: {character.anchors}.
   Age-appropriate changes: {stage.prompt}.
   Today's outfit: {day_seed} - unique, complete, season-appropriate.
   ```

3. `day_seed` is the only daily change (season, weather, occasion). The
   anchors and the stage text are constant that day. Don't improvise per
   day: the master prompt is tested as a whole.

Verify a stage swap by looking at the output: identity drift (different
face, hair family, eye color, signature marks) means re-roll the portrait -
never the birthdate.

## Milestones

Milestones are pre-drawn and inspected animations filed at fixed ages.
When the age crosses a milestone age:

- Play it once, as a premiere, before returning to the normal portrait.
- If several crossings were missed (a long absence), play them in order.
- After playing, record it as played so it never replays for the same
  generation.

Nothing in the lifecycle is generated live. At a crossing you play the filed
animation; you do not invent one.

## Daily clothes

Daily novelty comes from the `daily_clothes_prompt`, parameterized by:

- character config - constant anchors,
- age config - stage-appropriate changes,
- day seed - season / weather / occasion, the only daily variable.

The prompt is tested before it is trusted: across every stage and several
seeds, every output inspected. Identity drift = fail. Age-inappropriate =
fail. Tighten, re-run until a full pass is clean, then lock it. Any change
to the prompt re-opens testing.

## Graduation and turnover

Nobody dies.

1. At `lifespan_years` the elder **holds** at that age - no decay, no guilt.
2. On the user's next visit, play the graduation animation.
3. File the final portrait in the **ancestors gallery**. Nothing is ever
   deleted.
4. Start generation + 1 at the preset's start age, carrying exactly **one**
   inheritance (the preset names it: Pip's red cap, Luna's gold star).

`mode: "persistent"` with `lifespan_years: null` keeps one immortal avatar
instead - same rules, no turnover.

## Custom characters

`avatar-template.json` is the blank package: fill `character`, keep the
stage table shaped for your subject, write the milestones, and test the
daily-clothes prompt. The scale is independent of the subject: person,
butterfly, flower, moon, tree - swap the stage table and the milestone list,
keep the engine.

## File layout (suggested)

```
me/
  avatar.json            # the life: prompts + birth record
  ancestors/
    generation-1.png     # graduated portraits, kept forever
    generation-1.json    # snapshot of the state at graduation
  cache/
    2026-12-07.png       # today's portrait (derived, safe to delete)
```

## Guardrails

- One avatar, one birth record; every surface reads the same state.
- Age is earned by time only - never purchasable, boostable, transferable.
- Lost state file: say so and start a new birth record openly. Never invent
  a birthdate to fake an age.
- Leaving the harness leaves the aged avatar and the gallery behind; a new
  home starts at 0.

## Quick recipe

```sh
cp presets/pip-the-kid.json my-avatar.json
# set state.born to today
# each visit:
#   1. compute the age
#   2. render the stage portrait with today's seed
#   3. if a milestone was crossed, play the filed animation
#   4. at lifespan, play graduation, file the ancestor, start generation + 1
```
