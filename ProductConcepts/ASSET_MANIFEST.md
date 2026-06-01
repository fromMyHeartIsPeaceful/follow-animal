# Art Asset Manifest

Updated: 2026-06-01

## Summary

- Total tracked art files in `ProductConcepts/`: 46 bitmap files.
- Additional root review image: `p0_concept_contact_sheet.jpg`.
- Approximate art directory size: 201 MB.
- Primary target canvas for v2 screens: 1320 x 2868 px.

## Asset Groups

### `P0Images/`

First concept batch with 8 PNG screens:

- onboarding / step permission
- home flower growing
- bloomed flower noticed by an animal
- gift flower confirmation
- animal home with gifted flower
- photo selfie memory
- animal list / village
- health steps permission read state

### `P0WalkFlowerLoop/`

First-pass emotional-loop concept frames with 7 PNG screens and 1 JPG contact sheet:

- walking connects to the app
- steps nourish a flower
- flower is seen by an animal
- flower gifting moment
- animal home garden
- photo memory selfie
- animal tab neighborhood

### `P0Images_v2/`

Expanded P0 batch with 14 PNG screens and 1 JPG contact sheet:

- onboarding / step permission
- Home garden day idle
- Home garden night idle
- Home step card empty
- Home step card ready
- growth applied
- bloom state
- animal passing
- gift dialog overlay
- animal map
- animal home detail with empty slots
- animal home with received flower
- photo album
- photo selfie message detail

### `P0Images_v2_refined/`

Refined v2 batch with 14 PNG screens and 1 JPG contact sheet. This pass preserves the main illustration content while normalizing same-type UI panel geometry and bottom navigation strips.

## Prompt Documentation

Use `PROMPTS.md` for the consolidated reusable prompt stem, negative prompt, screen-level prompt notes, and implementation guidance. Batch-specific details remain in each folder's README and style guide.

## Packaging Note

The resource files are committed directly so GitHub can preview individual images. A local zip can be generated for handoff, but it should stay outside Git because the compressed package is expected to exceed GitHub's single-file size limit.
