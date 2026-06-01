# Follow Animal Art Prompts

This document consolidates the prompt direction used by the current P0 concept assets and can be reused for future image batches. It is written as a production prompt guide rather than a literal generation log.

## Core Prompt Stem

Use case: ui-mockup / illustration-story

Asset type: full iPhone 17 Pro Max app concept screen, 1320 x 2868 portrait, complete screen mockup, not a cropped illustration

Style: warm watercolor storybook garden, soft golden light, hand-painted paper texture, gentle rounded forms, cozy cottage garden, clay pots, wooden fences, small paths, tiny flowers, lantern glow, soft rounded cute animal characters, calm emotional tone, rounded parchment UI, icon-only navigation

Shared UI: fixed bottom navigation with three icon-only tabs; Home uses a flower pot or sprout icon, Animal Homes uses a cottage or animal-home icon, Memories uses a photo/card icon; active tab appears in a raised warm cream capsule with subtle shadow; inactive tabs are simple brown watercolor icons without labels

Negative prompt: no readable letters, no numbers, no labels, no currency, no trophies, no streaks, no scores, no hard vector UI, no photorealism, no 3D plastic, no sci-fi UI, no neon saturation, no mismatched bottom navigation

## Canvas And Composition Rules

- Final output size: 1320 x 2868 px, portrait.
- Keep every image as a full-screen app concept.
- Avoid readable UI text inside the generated bitmap; use blank cards, short placeholder lines, icons, and empty buttons.
- Reserve the app's real Chinese copy for native UI overlays.
- Keep the main illustration area from roughly 0-2050 px.
- Use the bottom card zone from roughly 2050-2580 px when a screen needs controls or status panels.
- Keep the bottom navigation footprint from roughly 2580-2868 px.
- Leave enough clean space for future animated elements, tappable UI, and native app copy.

## Screen-Level Prompt Notes

### Onboarding / Step Permission

Create a gentle first-run screen where real walking connects to the app world. Show a calm path leading into a small garden world, with soft health/step permission symbolism expressed through icons and blank UI panels. Keep it warm, trustworthy, and non-technical.

### Home Garden Day Idle

Use a fenced user garden as the source of truth: four flower pots, cozy cottage, small gate, lantern, flowers, and an open path below for future animal walk-by animation. Use daytime golden light and preserve room for app UI overlays.

### Home Garden Night Idle

Use the same geometry as the day Home screen. Change only the time mood: night sky, softened contrast, lantern glow, warm window light, and quiet garden ambience. Do not move primary pots, cottage, or navigation layout.

### Step Card Empty

Show a parchment-like bottom card for converting steps into growth resources. Include water, sunlight, and nutrient/soil sparkle as three circular icons with mostly empty progress bars. Treat them as natural care states, not game currencies.

### Step Card Ready

Use the same layout as the empty step card, but fill the progress bars and make the three circular icons feel tappable with subtle glow. Keep the concept static; imply animation through placement, glow, and readiness.

### Growth Applied

Show the Home garden immediately after applying a growth resource. Keep the garden consistent and show a subtle visual response around the flower pot: gentle sparkles, moisture, sunlight, or soft growth energy. Avoid coins, rewards, score language, and exaggerated game feedback.

### Bloom State

Show the flower blooming in the user's garden. The moment should feel emotionally rewarding and quiet rather than competitive. Use warm light, delicate petals, and a clear focal point while leaving UI-safe areas intact.

### Animal Passing / Notices Flower

Show a soft animal resident passing along the open path and noticing the bloomed flower. Keep the animal cute, rounded, calm, and expressive without text. The screen should imply the flower has social meaning.

### Gift Dialogue Overlay

Create a modal overlay on top of the Home garden. Dim the Home background, show a small animal portrait or animal figure, a parchment dialogue panel, and blank rounded action buttons. This is an overlay, not a separate scene transition.

### Animal Map

Create a village-map style screen with small cottages, paths, fences, animal avatar markers, and some locked or faded homes. The map should imply a future cast of about 10 animal homes while keeping the Animal Homes tab active.

### Animal Home Detail Empty Slots

Show a second-level private animal garden after tapping an animal home. Include the animal's house, resident animal, and at least four flower-pot bases or empty slots. The space should feel like a counterpart to the user's Home garden.

### Animal Home Received Flower

Use the same animal home detail composition, but place the gifted flower into one slot. Make the resident animal's home feel cared for and emotionally connected to the user's walk.

### Photo Album

Use scrapbook paper style with polaroid-like cards, taped corners, floral decoration, blank note lines, and the Memories tab active. Keep all text unreadable or represented by short placeholder lines.

### Photo Selfie Message Detail

Show a close-up memory detail: an animal selfie/card, floral decorations, blank message lines, and warm scrapbook materials. The screen should feel like a keepsake received after gifting a flower.

## Product Loop Prompt

For concept batches that need to explain the emotional loop, use this story sequence:

1. Real walking connects to the app.
2. Steps nourish a flower.
3. The flower grows and blooms.
4. A passing animal notices the flower.
5. The user chooses to gift the flower.
6. The flower appears in the animal's garden.
7. The animal sends back a photo memory or selfie.
8. The Animal Homes tab gradually becomes a neighborhood of animal residents.

## Implementation Notes

- Keep generated art as background or illustration layers, not final text UI.
- Add real copy, buttons, accessibility labels, and dynamic state in the app layer.
- Future implementation-ready passes should split transparent or isolated assets for flower pot stages, nourishment icons, resident portraits, selfie card frames, and animal home garden slots.
