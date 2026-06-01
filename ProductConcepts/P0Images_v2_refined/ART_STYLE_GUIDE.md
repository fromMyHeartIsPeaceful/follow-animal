# P0 Art Framework v2

## Canvas

- Final image size: 1320 x 2868 px, portrait, full iPhone 17 Pro Max screen.
- Every screen is a complete mockup, not a cropped illustration.
- No readable UI text inside generated images. Use blank cards, short placeholder lines, icons, and empty buttons.
- Keep the same bottom navigation footprint across primary screens.

## Locked Art Style

Warm watercolor storybook garden, soft golden light, hand-painted paper texture, gentle rounded forms, cottage garden details, clay pots, wooden fences, small paths, tiny flowers, and cozy lanterns. Characters are soft, rounded, cute, and calm. Avoid saturated neon colors, hard vector edges, photorealism, 3D plastic, sci-fi UI, readable text, coins, trophies, streaks, scores, or game currency.

## Shared UI Template

- Top safe area: quiet, mostly illustration or empty ambience.
- Main illustration zone: 0-2050 px, with the active scene centered and enough room for future animated elements.
- Bottom card zone: 2050-2580 px when needed. Use parchment-like rounded cards with stitched or hand-drawn borders.
- Bottom navigation: 2580-2868 px. Three icon-only tabs:
  - Flower pot or sprout icon for Home.
  - Cottage or animal-home icon for Animal Homes.
  - Photo/card icon for Memories.
- Active tab: slightly raised rounded capsule with warm cream fill and subtle shadow.
- Inactive tabs: simple brown watercolor icons, no labels.

## Page Rules

### Home Garden

Use the PDF Home reference as the source of truth. Preserve the composition: fenced user garden at top, four flower pots inside, cozy cottage, lantern, small gate, and an open path below for future animal walk-by animation. The bottom step card area remains as an empty card shell unless the specific screen is about step-card states.

Day and night Home screens must have the same geometry and elements. Night changes only lighting, sky/time mood, and lit lantern/window glow.

### Step Card

Use the PDF step-card reference. Show water, sunlight, and nutrient options as three circular icons with matching progress bars. Ready state fills the progress bars and makes the circles look tappable. Static concept only; animation is implied by icon placement and glow.

### Animal Map

Use the PDF animal map reference. Show a draggable village-map style screen with several small cottages, paths, fences, animal avatar markers, and some locked/faded homes. Keep the same bottom navigation.

### Animal Home Detail

This is a second-level page reached by tapping one animal home. It should feel like a private garden similar to the user's Home garden. Include the animal's house, the resident animal, and at least four flower-pot bases or slots. Keep the same bottom navigation style.

### Photo / Memory Pages

Use a scrapbook paper style with polaroid-like cards, taped corners, floral decorations, and blank note lines. Keep the photo tab active in the bottom navigation. No readable text.

### Dialogue Overlay

The gift dialogue is not a separate scene transition. It appears as a modal overlay on top of the Home garden: dimmed Home background, animal portrait or small animal, parchment dialogue panel, and blank rounded action buttons.

## Reusable Prompt Stem

Use case: ui-mockup / illustration-story
Asset type: full iPhone 17 Pro Max app concept screen, 1320 x 2868 portrait
Style: warm watercolor storybook garden, hand-painted paper texture, soft golden light, cozy cottage garden, rounded parchment UI, icon-only navigation, no readable text
Shared UI: fixed bottom navigation with three icon-only tabs, active tab in a raised cream capsule, inactive tabs as simple brown watercolor icons
Negative prompt: no readable letters, no numbers, no labels, no currency, no trophies, no streaks, no hard vector UI, no photorealism, no sci-fi, no mismatched bottom navigation

