# 🏊 Swimming Steroid

**Pace, laps and pool time without guesswork.**

Built for swimmers and triathletes: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Session log** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Swimming Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Pace per 100 m: Distance (m) = 1500, Time (minutes) = 30 → **120.00 sec/100m**
- Laps for distance: Distance (m) = 2000, Pool length (m) = 25 → **80.00 laps**
- Session distance: Sets = 8, Metres per set = 200 → **1,600.00 m**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/swimming-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Session log board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Pace per 100 m** (sec/100m)
- **Laps for distance** (laps)
- **Session distance** (m)
- **Calories estimate** (kcal)
- **Stroke rate** (strokes/min)
- **Distance per stroke** (m)
- **CSS pace estimate** (sec/100m)
- **Weekly volume** (m/week)
- **Open-water time** (min)
- **Wetsuit buoyancy guide** (mm neoprene)
- **Pool cost per session** (€)
- **Turns saved time** (sec)

## Honest limits

- Planning estimates only: conditions, bodies and gear vary — check local rules, weather and safety guidance, and stop if anything hurts or feels unsafe.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
