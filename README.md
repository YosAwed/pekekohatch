# Pekeko Hatch

Pekeko is a custom Codex pet derived from the reference character design in this repository. The final installable pet package is in `pets/pekeko/`.

## Install

Copy the pet folder into your Codex pets directory:

```sh
mkdir -p ~/.codex/pets
cp -R pets/pekeko ~/.codex/pets/
```

Then select `pekeko` as the active pet in Codex.

## Files

- `pets/pekeko/pet.json` - Codex pet manifest.
- `pets/pekeko/spritesheet.webp` - Final 1536x1872 animated spritesheet.
- `run/final/` - Final generated atlas outputs and validation.
- `run/qa/contact-sheet.png` - Visual QA contact sheet.
- `run/qa/videos/` - Per-state animation previews.

## Validation

The generated pet passed hatch-pet validation with no errors or warnings:

- `run/qa/review.json`
- `run/final/validation.json`
