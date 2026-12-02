# Build notes — Cutest Kitten Picture (kitten)

Competition: u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115 ($2, winner-takes-all).
Opened 2026-12-02 21:00 WIB; this session started 21:05 WIB (after open, transcript gate OK).
Round 1 cutoff: 2026-12-03 05:00 WIB. Deadline: 2026-12-03 21:00 WIB.

## Gemini combo

- Design round: gemini-3-flash-preview gave 3 concepts (firefly boop, woolen
  stowaway/sweater, soap bubble). gemini-3.5-flash FAILED 3x (HTTP 503) + 1x
  timeout; gemini-3.6-flash FAILED (503/429); gemini-2.5-flash FAILED twice
  (429/timeout) — all attempted, only gemini-3-flash-preview answered tonight.
- Review round: gemini-3-flash-preview ranked the 4 generated variants:
  1. sweater (B) — warmth + direct eye contact; 2. firefly (A) — off-camera
  gaze costs it; 3. bubble (C) — stunning but "more technical, less
  warm/cuddly"; 4. butterfly (D) — butterfly covers one eye, breaks warmth.
  Suggested tweak: slightly high-angle shot for the sweater to stress smallness.
- Tweak VERDICT: TRIED (sweater v2) and REJECTED on visual inspection — the
  high angle made the face smaller and darker, hurting "reads at a glance"
  and warmth. Kept sweater v1.
- Second-opinion attempts (3.5-flash, 2.5-flash) both failed again tonight,
  so the final pick rests on the 3-flash-preview review + my own visual
  comparison of all 5 renders.

## Variants generated (media.generate_image, 1600x1600 PNG)

- kitten-firefly — ginger kitten, amber eyes, firefly on grass blade (2,948,104 B)
- kitten-sweater — grey kitten, blue eyes, cable-knit sweater, fireplace (3,368,685 B) ← CHOSEN
- kitten-bubble — calico kitten, rainbow eyes, soap bubble on nose (3,159,784 B)
- kitten-butterfly — white kitten, butterfly on nose (2,555,546 B)
- kitten-sweater-v2 — high-angle retry of sweater (3,410,009 B) — rejected

Final pick rationale: sweater v1 wins the judge's top-weighted criteria —
warmth (criterion 2: trusting blue eyes, pink paw, cozy fireplace) and
instant read (criterion 1/5: face fills frame, direct gaze). The bubble is
fresher (criterion 4) but the judge weighs warmth above freshness, and the
bubble's heavy rainbow eye reflections read slightly uncanny next to the
sweater's pure "melt" moment.

## Final asset

- Source: variants/media-generation-kitten-sweater-0-118d065e-e4e1-473b-b069-ece156165952.png
- Resized 1600→1024 (Lanczos), JPEG quality 92: 255,261 bytes, 1024x1024.
- Embedded base64 in main.ts; main.ts writes /output/entry.png deterministically.

## Validation

- `node main.ts` run twice → byte-identical /output/entry.png (see validation below).
- Gate check: JPEG magic bytes OK, 255,261 ≤ 1,048,576 bytes, 1024x1024 ≤ 1024x1024.
- grade-local: NOT runnable for this kit — `makefun grade-local` refuses:
  "its scorer and reference data are not published in the kit, so the house
  grades it from its competition directory". The RULES say the same
  (program/v1: scorer stays on the server). Local validation above reproduces
  the sealed gate exactly (format/size/dimensions) plus determinism and
  runtime; that is the maximum check possible before submit.
