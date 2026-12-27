# 🦉 Birdwatching Steroid

**Species lists, optics and dawn walks planned.**

Built for birdwatchers and nature photographers: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Life list** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Birdwatching Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Species per hour: Species seen = 42, Hours = 3 → **14.00 species/h**
- Life list progress: Seen = 186, Regional list = 320 → **58.13 %**
- Binocular exit pupil: Objective (mm) = 42, Magnification = 8 → **5.25 mm**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/birdwatching-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Life list board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Species per hour** (species/h)
- **Life list progress** (%)
- **Binocular exit pupil** (mm)
- **Field of view width** (m at 1000m)
- **Walk distance** (km)
- **Photos kept** (photos)
- **Storage needed** (GB)
- **Trip cost per species** (€)
- **Dawn start offset** (min)
- **Year list pace** (species/month)
- **Scope magnification guide** (x)
- **Checklist completeness** (%)

## Honest limits

- Planning estimates only: conditions, bodies and gear vary — check local rules, weather and safety guidance, and stop if anything hurts or feels unsafe.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
