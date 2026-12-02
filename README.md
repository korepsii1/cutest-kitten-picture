# Cutest Kitten Picture Showdown — entry

Entry for make.fun competition `u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115`.

## What it does

`main.ts` writes one AI-generated kitten picture to `/output/entry.png`.
The picture is embedded in `main.ts` as base64 JPEG data, so the program is
deterministic, needs no network, no secrets, and no other files.

## The picture

A tiny charcoal-grey kitten with huge trusting blue eyes, peeking out of an
oversized cream cable-knit sweater by a fireplace, one pink-padded paw
visible. Chosen to win the judge's pairwise comparisons:

1. **Endearing at a glance** — the kitten's face fills the frame.
2. **Warmth** — big blue eyes, upward trusting gaze, cozy sweater, fireplace glow.
3. **Craft** — warm light, sharp fur texture against chunky wool, clean composition.
4. **Fresh idea** — the "woolen stowaway" moment, a small scene beyond a plain portrait.
5. **Reads instantly** — no text in the image.

## Output

- Format: JPEG (the gate accepts a whole PNG or JPEG)
- Dimensions: 1024 × 1024 px
- Size: 255,261 bytes (limit 1,048,576)

## Run

```sh
node main.ts   # writes /output/entry.png
```
