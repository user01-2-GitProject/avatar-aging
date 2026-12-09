# Integration Survey - Our Own Projects

> **Earlier design reference.** This document describes the original prototype. For the current draft, start with [SKILL.md](../SKILL.md) and its linked references. The earlier ages, milestones, and turnover rules are not instructions for the current skill.

Where aging avatars could plug into the things we already build. Each entry
names the real surface in the code, what would age, and the smallest
honest hook.

The rule that makes this different from a sticker pack: **the age is the
retention**. A face that has lived with the user for months is not something
they abandon when they switch harnesses.

## NEON

### NEON MobileApp (React Native)

- **Surface:** `MobileApp/components/Avatar.tsx` - the profile picture from
  `/api/me` (`avatar_url`), with an initial-letter fallback. Rendered on the
  profile and settings screens (`app/profile.tsx`, `app/settings.tsx`).
- **What could age:** the account avatar. `Avatar` already takes `url`,
  `initial`, `size`, `bg` - it is the single choke point for every avatar in
  the app.
- **Hook:** add an optional `age`/`stage` badge and let the avatar image be
  the current-stage portrait. The component stays dumb; a
  `useAvatarLife()` hook reads `avatar.json` state and returns the portrait
  URL. Milestone premieres can reuse the existing modal/screen patterns.
- **Why it fits:** one component, many screens - a single change gives the
  whole app an aging identity.

### NEON Website (Next.js)

- **Surface:** `Website/app/settings/page.tsx` - `settings-avatar` block.
- **What could age:** the same account avatar as the app (shared state, one
  birth record).
- **Hook:** render the stage portrait server-side from the shared state
  file; the settings page becomes the place to see your ancestors gallery.

### NEON Podcasts

- **Surface:** the podcast app snapshots under
  `Research-Development-Department/development/neon-podcasts-app`.
- **What could age:** show/host artwork - an episode host avatar that ages
  across a season.
- **Hook:** the stage portrait is just an image URL; the existing artwork
  pipeline can serve it.

## SPQR

### spqr-android (Kotlin/Compose)

- **Surface:** `model/Task.kt` defines `Personality { Off, Cicero, Agrippa }`;
  `BridgeClient.assignTask(...)` carries it; the chat UI renders the agent.
- **What could age:** each personality's persona avatar. Cicero and Agrippa
  can be presets with their own life; the avatar shown next to a message is
  the current stage.
- **Hook:** a `Personality -> avatar.json` map, age computed on message
  render. No new backend: the JSON ships in assets.

### spqr-desktop (Hermes desktop - Electron + React)

- **Surface:** profiles (`apps/desktop/src/store/profile.ts`) and the **pet
  system** (`pet-gallery.ts`, `pet-overlay.ts`, `pet-plugin-messages.ts`,
  `pet.test.ts`).
- **What could age:** pets and profile identities. The pet gallery is
  already a collection of persistent companions - giving each pet a birth
  record makes the gallery an ancestors gallery by construction.
- **Hook:** extend the pet record with `avatar.json` state; the overlay
  computes the stage; the gallery shows generations. This is the strongest
  fit in the whole survey because the pet system already has the
  persistence and the collection UI.

### SPQR-bridge (Python MCP server)

- **Surface:** the bridge delegates bounded tasks between agents.
- **What could age:** the bridge's own identity - or, better, expose avatar
  state as an MCP resource so every connected agent reads the same truth.
- **Hook:** add a read-only resource `avatar://state` returning
  `{age, stage, generation}` and a note tool. One birth record, many agents.

### Hermes / iggy herself

- **Surface:** `~/.hermes/assets/avatar.png` - a static avatar asset.
- **What could age:** iggy's face. This is the install that the avatar pick
  (viboard card `avatar-aging-069`) unblocks.
- **Hook:** replace the static asset lookup with the stage portrait; the
  ancestors gallery lives beside the asset directory.

## avatar-aging itself

- The skill and presets are the source of truth. Every integration above
  should consume this repo, not fork its rules: one JSON shape, one
  interpretation of age.

## Cross-cutting notes

- **One record, many surfaces.** Keep `avatar.json` in a synced location
  (the board already uses Syncthing) and let each surface read it. Two
  copies means two ages.
- **Pre-drawn art is the hard part.** The JSON is free; the stage portraits
  and milestone animations are the cost. Start with one preset (Pip) and
  one surface (the pet overlay) before spreading.
- **Don't gamify the age.** No streaks, no boosts, no purchases - the whole
  point is that it can only be earned by staying.
