# Avatar Aging

An avatar with a life. It ages in real time at an accelerated rate, so the
user watches it live its life — and a face that has lived with you for months
is not something you abandon when you switch harnesses. The age is the
retention: it can only be earned by staying.

It is not a bot and needs no engine. The avatar is a picture; whatever wears
it just displays its current stage. The whole system is **a set of prompts in
one JSON**, plus a birthdate. If it has a face and can read a JSON, it can
grow old. (The pattern is proven daily by iggy's own model: fixed identity
anchors, new outfit every morning, never drifts.)

## The package

One `avatar.json` per avatar — same shape as the pet packages (pet.json) the
harnesses already read. It carries: subject, rate, start age, lifespan,
mode, the character's identity anchors, stage prompts, milestone prompts,
the daily-clothes prompt, and the state block (birthdate + generation).
**The prompts are the system; the state block is the only part that changes.**
Blank template: `avatar-template.json`.

## The rules

1. **Rate: 1 real day = 1 avatar year** (`days_per_year: 1`). Day 1 brings
   the first visible change; a child in a week, grown in ~3 weeks, elder in
   ~2 months. One knob — turn it, never redesign around it.
2. **Age is computed, never stored.** Age = `start_age` + days since the
   birth record ÷ `days_per_year`. The birthdate never moves; resetting it
   is a rebirth — deliberate and user-visible, never a side effect.
3. **Start age 5** for people — the first day of elementary school. A fresh
   avatar is a kindergartner: basics yes, knows nothing of your world yet.
   (18 is the other sane start, for avatars that must arrive professional.)
4. **Stages** (people): 5 arrival · 6–12 kid · 13–20 teen · 21–39 adult ·
   40–64 mature (grey at the temples) · 65+ elder (full patina, venerable,
   never decrepit). Identity anchors — face, hair family, eye color,
   signature marks — never change; age changes the surface only. Statues age
   as deepening patina and kintsugi gold repair; animals as coat and grey
   muzzle.
5. **Milestones are pre-drawn and inspected — no exceptions.** The story
   beats, at fixed ages: 5 first day of school · 6 first favorite thing · 7
   learning to ride a bike · 8 gap-tooth grin · 10 first win · 13 the change
   · 16 first keys · 18 graduation · 21 moving out · 30 settled, signature
   look locks · 40 reading glasses · 50 grey at the temples · 65 the elder.
   Beats stay (firsts, growth, mastery, settling, venerating); products may
   re-skin them. Nothing in the lifecycle is generated live — at a crossing,
   the filed animation plays as a premiere.
6. **Daily clothes are the daily novelty**, from ONE perfected master
   prompt, parameterized: character config (constant anchors) + age config
   (stage-appropriate) + day seed (season/weather/occasion — the only daily
   change). Test before trusting: run it across every stage and several
   seeds, inspect every output (identity drift = fail, age-inappropriate =
   fail), tighten, re-run until a full pass is clean, then lock it. A prompt
   change re-opens testing.
7. **Nobody dies.** No decay, no sickness, no guilt; an avatar left alone
   simply waits, exactly as old as it was. Mode of record: **life cycle**
   (`lifespan: 100`). The turnover waits for a witness — the elder holds at
   100 until the user's next visit, then the graduation animation plays and
   the portrait joins the **ancestors gallery**, kept forever, nothing ever
   deleted. A new avatar arrives at 5 carrying ONE inheritance (favorite toy,
   glasses, signature color, name echo); generation increments. Persistent
   mode (`lifespan: none`, one immortal avatar) remains a config.
8. **The scale is independent of the subject.** Person, butterfly, flower,
   moon, tree — swap the stage table and the milestone list, keep the
   engine. People are the subject of record for the current build.
9. **Age is earned by time only** — never purchasable, boostable, or
   transferable. Leaving the harness leaves the aged avatar and the gallery
   behind; a new home starts at 0. Birthdays and stage crossings are small
   one-line events, never nagging.

## Presets — locked

A preset's start age, rate, lifespan, stages, and milestone ages are
properties of the character, **not user settings**. The art is pre-drawn to
fixed ages; a movable start would slide the story out from under it, and
every install would run a different life. Locked presets keep the defaults
persistent — the pre-drawn set is made once and shared by all. The user's
choice is which character; a custom life means writing a new preset from
the template.

- `presets/pip-the-kid.json` — **Pip**, the people default: starts at 5,
  lives to 100, hands a red cap down at every turnover.
- `presets/caterpillar.json` — **Marmalade**: egg → caterpillar → chrysalis
  → butterfly in ~2 real weeks; the turnover is a new egg.
- `presets/flower.json` — **Poppy**: seed → bloom → seed-head in ~3 weeks;
  the turnover is the scattering, every generation the same coral.
- `presets/moon.json` — **Luna**: the phases are the lifecycle, one phase a
  night or synced to the real moon; a gold star companion carries across
  generations.

## Guardrails

- One avatar, one birth record; every surface reads the same state.
- Verify a stage swap by reading the live image back; on identity drift,
  re-roll the portrait — never the birthdate.
- State file lost: say so and start a new birth record openly. Never invent
  a birthdate to fake an age.
