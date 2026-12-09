# Generate motion from prompts

The prompt and visual references produce the finished clip. No one hand-animates the doll. If the movement is hard to describe, use posed stills from the same full-body Blender camera as additional reference images. They explain the pose; they are not the animation.

## Reusable motion basics

The baseline is a walk cycle, standing, and sitting. Plan the sitting behavior as three pieces so it works in either direction: sit down, sit at rest, and stand back up. Standing at rest is the neutral pose. These are reusable character actions, not milestones.

## First test after milestone approval: one believable walk

Use one approved doll at one stage. Keep camera, background, clothes, light, and whole-body framing constant. Give the video model the full-body character image and, if needed, foot-contact and passing-pose stills. Use the supported reference inputs of the chosen tool; a written pointer to a file is not a visual reference. If the tool only accepts one image, give it one full-body doll posed for frame one, not the contact sheet. Keep the other poses beside you to judge the result.

Sample prompt:

> Generate a brief full-body shot of the supplied plush doll taking a few small, believable steps and settling. Use the reference's button eyes, tiny stitched smile, hair shape, fabric, and outfit throughout. Keep the camera fixed and the whole doll, including both feet, visible. Put the doll's weight over the planted foot. Keep that sole on the same spot until it lifts, then transfer the weight to the other foot. Let the sweater cuff settle a beat after the arm stops. No foot sliding, extra limbs, identity drift, camera movement, captions, or soundtrack. End in a stable standing pose.

Watch at normal speed, then step through the feet against a fixed point on the ground. If the foot slides, add a clearer grounded reference and regenerate. If the face changes, use the approved portrait again and remove unnecessary prompt changes. Add as many reference poses as the movement needs; 17 stills is the age-set budget and has no bearing on clip frame count.

## Weekly gestures

The dolls gain a smaller motion each week. Early gestures feel sweet and new; later ones feel like habits. Keep the face warm throughout. Weekly gestures are separate from baseline moves and from the five milestones. They become available with time, not because someone logged in. No announcement or catch-up reel.

**Suggested turn: week five.** Early examples: a big wave, a bouncy first step, a soft flop into a seat. Later examples: smoothing a cuff, shifting weight, or settling into the chair.

Before generating anything, compare these two descriptions of the same movement. Keep the doll, camera, framing, outfit, chair, and final pose identical:

- **Early sit:** drops onto the seat, feet bounce once, then still.
- **Later sit:** touches the chair, transfers weight, plush compresses, then still.

The difference should come from the movement, not a sad face or a camera cue.

## Five milestone clips

**Decided:** three in month one, two in month two. The gallery handoff and random replacement are separate, not milestone six. Ask for one readable action per clip. No labels, exact age cues, or added backstory.

**Suggested beats, not yet approved:**

| When | Internal beat | What the viewer sees |
| --- | --- | --- |
| Month one | Arrival | A small wave, then stillness. |
| Month one | Finding their stride | A tentative step becomes a steady one. |
| Month one | Settling in | They sit down and settle without the early bounce. |
| Month two | First silver | A small head turn catches the first silver thread. |
| Month two | An ordinary gesture | After getting up, they straighten the chair and move on. |

The owner still needs to choose the gestures and dates before production. For the optional butterfly, its existing six-pose order is a separate reference: if asked to make an emergence clip after approval, hold a beat on the wet wings before they open.

The [optional sunflower](sunflower.md) uses plant motion instead of walking, sitting, or standing. Its prompt examples are for review; the flower's exact gestures and dates still need approval.

## Accept only when

- Hair and both feet stay inside the frame, and screen scale does not jump.
- Identity and clothing match the reference from first to last frame.
- Feet have believable contact and weight shifts; loops close cleanly where a loop was requested.
- The pose and silhouette remain legible at the actual display size.
- The clip is generated and visually checked. A prompt or contact sheet alone is not a clip.
