# BJJ Training App: Handoff

## What this is

A single-page, mobile-first web app (`index.html`) for a BJJ white belt (1 stripe). It logs classes, tracks belt and stripes, keeps a checklist of fundamentals, and holds the user's game-plan flowcharts. No framework, no build step, no backend. All data lives in the browser's `localStorage` on the user's phone. The owner explicitly does **not** want backups, export/import, or accounts.

It started as a kettlebell strength plan built in claude.ai. The workout section was removed in favour of training-focused features (see "History" below).

## Files

- `index.html`: the entire app (HTML, CSS, and JS inline), about 650 lines. Named `index.html` so GitHub Pages serves it at the site root.
- `manifest.webmanifest`, `sw.js`: PWA manifest and service worker. Bump `CACHE` in `sw.js` on every deploy that changes any shell file, or phones keep the old copy.
- `fonts/`: self-hosted Barlow / Barlow Condensed woff2 (latin subset).
- `icons/`: `icon.svg` source plus 192, 512 and Apple touch PNGs.
- `bjj-workout.machines.html`: an older gym-machine version, kept only as a reference snapshot. Nothing links to it; safe to delete.
- `HANDOFF.md`: this file.

## Features

1. **Home: belt and stripe tracker.** Shows the user's real rank (belt color plus stripes on the rank bar) and "N classes since your last stripe · date". "Edit belt" opens a panel with:
   - A two-tap promotion button ("Got my 2nd stripe", or "Promoted to blue belt" after 4 stripes). It logs the promotion with today's date and resets the count.
   - "Fix your rank": belt color and stripe controls for corrections. These do **not** log a promotion.
   - "Current rank since": a date input to set or backdate when the current rank was awarded.
2. **Home: log a class.** Gi / No-gi toggle (remembered), date (defaults to today, future dates rejected), "What did you cover?", and "What worked, what to fix". Only the button tap is required. The card also shows "Working on: …", which rotates daily through techniques marked Drilling.
3. **Home: progress.**
   - Stats: classes logged, this week, and since last stripe.
   - A 12-week classes-per-week bar chart.
   - The 15 most recent classes, with two-tap Remove.
   - A Promotions list, also with two-tap Remove. Removing a promotion does not change the current rank.
4. **Techniques tab.** 32 white-belt fundamentals in 8 position groups, each with a one-line key detail. Every technique can be marked Learned, Drilling, or Hitting (in rolls); tapping the active status clears it. Stat tiles show the totals, and the position picker shows a per-group count. Groups with a matching chart have a "See the game plan →" link.
5. **Game plan tab.** Flowcharts rendered vertically for mobile with the user's color coding:
   - teal = position/goal
   - blue = your move
   - pink hexagon = key detail
   - yellow = read their reaction

   The first five charts are **the user's own**: side control top, side control subs, side control defense (with an interactive IF checklist that lights up Sweep vs. Guard), top half guard, and Reverse De La Riva. Five **starter** charts follow: mount escapes, closed guard attacks, passing closed guard, back control, and back escape. These are general fundamentals, not the user's coach's wording. They are marked with a dashed picker pill and a "Starter chart · check the details with your coach" tag.

## Architecture notes

- **Routing**: hash-based, three tabs: `#home` (default), `#techniques` and `#flows`.
  - `fromHash()` returns one of those, or `home` for anything else. That keeps old links from the kettlebell version (`#workout`, `#day1`, `#day2`, `#progress`) working.
  - `render()` toggles a matching class on `<body>`. CSS shows the matching `.view` section (`#v-home`, `#v-techniques`, `#v-flows`).
  - Section ids deliberately don't match the hashes, so the browser never scroll-jumps to them. Tab changes scroll to the top.
- **Data**:
  - `BELTS`: belt colors, and their order for promotions.
  - `TECH`: technique groups, with stable `id`s and an optional `flow` link.
  - `FLOWS`: flowchart data. Node kinds are `start`/`act`/`key`/`dec`/`result`, plus `fork` and `check` steps, and `starter: true` for non-user charts.
- **User text** (class topic and notes) goes through `esc()` before `innerHTML`. Keep it that way.
- **Dates**: class dates and `rank.since` are stored as local midnight (what a date input means). "Classes since" counts classes strictly *after* the promotion day, since stripes are usually given at the end of class.
- **Charts**: hand-written inline SVG (`weeklyChart`). No chart library.
- **Pickers**: `fixPicker()` keeps the selected pill in view on re-render without scrolling the page.
- **Layout**: the tab bar is fixed at the bottom (`.tabbar`, outside `<main>`). `.wrap` bottom padding clears it, so change `--bar-h` if the bar height changes.
- **Theming**: CSS custom properties on `:root`, with dark-mode overrides under `prefers-color-scheme` and `[data-theme]`. Fonts are self-hosted Barlow and Barlow Condensed with system fallbacks.
- **Safe areas**: uses `viewport-fit=cover` and `env(safe-area-inset-*)` padding for iPhone notches.

## Data model (`localStorage` key: `bjj-plan-v1`)

One JSON object:

```json
{
  "classes": [
    { "id": 1764590000000, "t": 1764547200000, "gi": true,
      "topic": "Mount escapes", "note": "Hit the upa once." }
  ],
  "gi": true,
  "rank": { "belt": "white", "stripes": 1, "since": 1759449600000 },
  "promos": [ { "t": 1759480000000, "belt": "white", "stripes": 1 } ],
  "tech": { "scissor": 2, "upa": 3 },
  "techPos": "cg-b",
  "flow": "sc-def",
  "checks": { "sc-def-1": [0, 1] }
}
```

- `classes[]`:
  - `id`: `Date.now()` at save time; Remove uses it.
  - `t`: local midnight of the class date.
  - `gi`: boolean.
  - `topic`, `note`: free text.
- `gi`: the last Gi / No-gi choice.
- `rank.since`: optional, local midnight of the day the current rank was awarded.
- `promos[]`: `t` is the save time; `belt` and `stripes` are the rank reached.
- `tech`: technique `id` → 1 Learned, 2 Drilling, 3 Hitting. A missing key means not yet. Statuses are keyed by `id`, so technique names and cues can be reworded freely. Changing an `id` drops its status.
- `techPos`, `flow`: the selected group and chart. `checks`: the IF-checklist state per chart lane.
- **Legacy keys** from the kettlebell version (`day1-N`, `day2-N`, `day`, `history`, `progEx`) are left in place on phones that have them. Nothing reads them any more, and nothing deletes them.

All reads and writes are wrapped in try/catch; the app works (without saving) if storage is unavailable.

## Important: data does not carry over

`localStorage` is per origin. Anything the user logged in the original claude.ai artifact stays there. Once the app is hosted at a new URL, it starts fresh. The user chose no backups, so either accept the fresh start or (one time only, if they ask) write a small migration.

## Constraints and preferences

- Keep it a zero-build, single-file app unless there's a good reason to split it.
- No accounts, no backend, no backups, no export/import.
- Mobile-first; it's used one-handed at the gym.
- Keep the user's five flowcharts exactly as worded, with their color coding. Anything you add is a starter chart and must be labelled as one.
- The user is a beginner. Technique cues and starter charts stay at fundamentals level and defer to their coach.

## History

- The app began as a kettlebell strength plan: two single-bell days a week, animated stick figures, a rest timer, and workout progress charts. That whole section was removed in favour of the class journal, stripe tracker, technique checklist, and starter flowcharts.
- Old workout history is still in `localStorage` under `history`. If the user ever wants it back, it can be read from there.

## Suggested next steps

Done: PWA (manifest, service worker, self-hosted fonts), `navigator.storage.persist()`, and hosting on GitHub Pages.

1. Optional: let the user edit the technique list and game plan charts from inside the app.
2. Optional: a weekly class goal (the chart has no goal line yet; ask the user for their target rather than guessing).
