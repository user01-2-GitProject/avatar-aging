# Keyframes - Specifying Milestone Animation

> **Earlier design reference.** This document describes the original prototype. For the current draft, start with [SKILL.md](../SKILL.md) and its linked references. The earlier ages, milestones, and turnover rules are not instructions for the current skill.

Milestones are **pre-drawn and inspected - no exceptions**. A keyframe file
is the spec between the prompt and the finished animation: every drawing,
its hold, its purpose, the FX, and the camera. An animator (or an image
model) can execute it without inventing anything; a reviewer can verify it
without watching a video.

The target is **80s cel animation**: hand-inked, limited, held, glowing.
Think of the TV anime and film of the era - thick confident line work,
flat cel paint with one shadow tone, airbrushed FX, multi-exposure glows,
and the discipline of *on twos*.

## The 80s craft, in the terms we use

### Exposure - the heartbeat

Film is 24 frames per second; animation is rarely drawn 24 times. Drawings
are **held** for 1-3 frames:

- **on ones** (24 drawings/s) - only for fast action, smears, FX flicker.
- **on twos** (12 drawings/s) - the default. Everything is on twos.
- **on threes** (8 drawings/s) - calm dialogue, holds, backgrounds.
- **holds** - a single drawing held 4-12 frames. The hold *is* the
  performance: an 80s close-up lives on a held key with a moving glow.

### The drawing hierarchy

- **Key** - an extreme: the pose that tells the story.
- **Breakdown** - the drawing between keys that decides the path and the
  spacing.
- **Inbetween** - the drawings that connect; in limited animation there are
  very few.
- **Smear** - one distorted drawing at the fastest point of a move,
  stretched in the direction of travel.
- **Hold** - no new drawing; the previous one is exposed longer.

### Timing charts

The timing chart is a written note beside each key: which inbetweens, how
many, spaced where. We record it in `frames[].note` and in the
`timing_chart` block, so the intent survives the drawing.

### Limited animation

80s TV animation reuses what it can: a held body with a moving mouth, a
blinking eye on a held face, a pan over a painted background. Do the same:
**one thing moves per beat**. It reads as style, not laziness.

### Multi-exposure FX

Glows, speed lines, sparkles, and lightning were shot separately and
composited - multiple exposures on the same frames. Our `fx` layer names
each effect, its frame range, and its exposure (how often it re-randomizes).

### The camera

A multiplane camera: background, character, and FX move at different
speeds. Pans, trucks, and pushes are keyed like drawings. A slow push-in on
a held key is the cheapest, most 80s drama there is.

## The 80s look - style rules

1. **Line:** hand-inked, variable weight, open at the highlights; never a
   uniform vector stroke.
2. **Paint:** flat cel color plus exactly one shadow tone; highlights are
   white or a lighter tint, not gradients.
3. **Registration:** the cel is allowed to miss the background by 1-2 px.
   Perfect registration looks digital.
4. **Palette:** warm paper, ink black-brown, saturated primaries for the
   character, muted backgrounds - a painted backdrop against a bright cel.
5. **Glow:** airbrush white-hot core with a colored falloff, exposed on
   twos or threes so it flickers.
6. **Grain and gate weave:** film grain over everything; the frame drifts
   by a pixel now and then. This is what makes it read as film.
7. **Chromatic aberration:** 1 px red/cyan offset at the edges, stronger at
   the frame border.
8. **Vignette:** soft, warm, never a black circle.
9. **Transitions:** star wipe, iris, cross dissolve on twos - used with
   commitment.
10. **Detail level:** more detail than a modern flat style, less than a
    painting. Every surface gets line work; only faces get careful
    rendering.

## The keyframe file

One JSON per sequence. Schema, by example:

```json
{
  "id": "arrival-wave",
  "title": "Arrival - first day of school",
  "milestone": "arrival",
  "age": 5,
  "character": "pip-the-kid",
  "fps": 24,
  "exposure": 2,
  "duration_frames": 48,
  "loop": false,
  "style": "80s-cel",
  "beats": [
    { "at": 0, "name": "anticipation", "note": "backpack settles; she is not ready yet" }
  ],
  "layers": [
    { "id": "bg", "type": "background", "note": "school door, morning light" },
    { "id": "char", "type": "character" },
    { "id": "fx", "type": "fx" },
    { "id": "overlay", "type": "overlay", "note": "grain, gate weave, vignette" }
  ],
  "frames": [
    {
      "drawing": 1,
      "start": 0,
      "hold": 6,
      "kind": "key",
      "pose": "Pip age 5, too-big backpack, both hands on straps, leaning back",
      "note": "hold 6 - let the weight read"
    }
  ],
  "fx": [
    { "start": 10, "end": 16, "type": "glow", "params": { "color": "#ffd27a", "exposure": 2 } }
  ],
  "camera": [
    { "start": 0, "end": 48, "type": "push", "from": { "scale": 1.0 }, "to": { "scale": 1.04 } }
  ],
  "timing_chart": [
    { "key": 1, "to": 2, "inbetweens": 0, "note": "direct to breakdown" }
  ]
}
```

Field rules:

| Field | Meaning |
| --- | --- |
| `fps` | 24. Never change it; exposure does the work. |
| `exposure` | The default hold (2 = on twos). Individual frames override with `hold`. |
| `duration_frames` | Must equal the sum of every `frames[].hold`. |
| `frames[].kind` | `key`, `breakdown`, `inbetween`, `smear`, `hold`. |
| `frames[].hold` | In film frames, not exposure units. |
| `fx[].exposure` | How often the FX drawing changes: 1 = every frame, 3 = on threes. |
| `loop` | If true, the last drawing must match the first pose. |

## Writing one

1. **Name the beat.** One sentence: what changes in the character's life.
2. **Block the keys.** 3-6 extremes, each with a hold. Write the note first,
   the pose second.
3. **Break down.** Between each pair of keys, one breakdown that decides
   the path. Add smears only where motion is fastest.
4. **Fill inbetweens.** As few as will read. On twos, a 48-frame sequence
   has 24 drawings maximum - usually fewer.
5. **Chart the timing.** Write the holds as numbers and check the sum.
6. **Add FX and camera.** One FX idea, one camera move. More is less 80s.
7. **Verify against the anchors.** Every drawing keeps the identity
   anchors; only the surface ages. Re-roll the drawing, never the
   birthdate.

## Generating the drawings

- One prompt per drawing, built from the same master prompt as the daily
  clothes: anchors + age variables + this drawing's pose.
- Generate the **key poses first**, inspect them, then the breakdowns
  against the keys, then the inbetweens.
- Feed the previous drawing as reference to keep the face; inspect every
  output for drift.
- Draw the smear last - it is the one drawing allowed to be ugly.
- Assemble on twos, hold the holds, add grain and gate weave over
  everything.

## Verifying

- Holds sum to `duration_frames`.
- Every key drawing carries all identity anchors.
- The age in every drawing is the milestone's age - not one stage off.
- FX do not cover the face at the story beat.
- Loop files close: last pose matches first.
- Watch it at 12 fps (on twos) - if it reads there, it reads.

## Filed examples

- `examples/keyframes/arrival-wave-80s.json` - a 2-second arrival beat.
- `examples/keyframes/turnover-graduation-80s.json` - the cap handoff and
  star wipe at a generation turnover.
- `examples/keyframes/daily-idle-80s.json` - a subtle loop for daily
  clothes novelty.
- `examples/style-80s-cel.json` - palette, line, grain, and camera presets.
