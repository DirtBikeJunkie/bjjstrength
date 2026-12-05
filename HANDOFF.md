# BJJ Training App: Handoff

## What this is

A single-page, mobile-first web app (`index.html`) for a BJJ white belt (1 stripe). It logs classes, tracks belt and stripes, holds the user's game-plan flowcharts, and turns those charts into spaced-repetition flashcards. The user's main problem is recall under pressure: they know the moves but can't pull them up mid-roll. The flashcards exist for that. No framework, no build step, no backend. All data lives in the browser's `localStorage` on the user's phone. The owner explicitly does **not** want backups, export/import, or accounts.

It started as a kettlebell strength plan built in claude.ai. The workout section was removed in favour of training-focused features (see "History" below).

## Files

- `index.html`: the entire app (HTML, CSS, and JS inline), about 800 lines. Named `index.html` so GitHub Pages serves it at the site root.
- `manifest.webmanifest`, `sw.js`: PWA manifest and service worker. Bump `CACHE` in `sw.js` on every deploy that changes any shell file, or phones keep the old copy.
- `fonts/`: self-hosted Barlow / Barlow Condensed woff2 (latin subset).
- `icons/`: `icon.svg` source plus 192, 512 and Apple touch PNGs.
- `bjj-workout.machines.html`: an older gym-machine version, kept only as a reference snapshot. Nothing links to it; safe to delete.
- `HANDOFF.md`: this file.

## Features

Tabs, in bottom-bar order: **Flashcards** (the home page, where the app opens), **Journal**, **Game plan**.

1. **Flashcards tab (home page).** Cards are generated from the game plan charts, so they always match them.
   - **Look:** each card is a paper index card on a small stack: cream paper, a red rule under the header, and blue ruled lines. Dark mode uses a dark-paper version.
   - **Front ("Question"):** the path so far, drawn with the chart's own node colors, and a dashed **?** where the answer goes.
   - **Back ("Answer"):** the same path faded, with the answer at full strength.
   - **Turning over:** tapping the card or "See the answer" turns it over in 3D. The user then grades it "✗ I was wrong" or "✓ I was right". The action buttons float just above the tab bar so they're always in thumb reach.
   - **Wording:** all flashcard text is plain English for ESL readers: no idioms, phrasal verbs or contractions. Keep it that way. The user's own chart wording is shown as written.
   - **Decks:**
     - **All**.
     - **First moves**: one "what are your options from here?" card per chart, for a quick pre-class review.
     - **One deck per chart**: 5–7 cards each.
     - **Key details**: a starter deck with one card per technique, 32 white-belt fundamentals with a one-line cue each.
   - **Card kinds per chart:**
     - Options from the start.
     - "What is the next step?" for every step. The prompt becomes "What do you look for?" before a reaction node and "What is the result?" before a result.
     - "What do you do?" for each fork option.
     - "What do you check first?" for an IF checklist.
   - **Scheduling:** Leitner boxes. "I was right" moves a card up a box and pushes it out 1/3/7/16/30 days. "I was wrong" drops it to box 0, due today, and requeues it within the round. A round is the due cards plus up to 10 new ones, shuffled. New cards are taken in deck order, so the user's own charts are learned first.
   - **Practice rounds:** when nothing is due, "Study all N cards" runs a practice round. It does not push cards further out, but "I was wrong" still reschedules.
   - The back of each card links to its chart ("Open this chart →"), and every chart has a "Study this chart with flashcards" button.
2. **Journal tab: belt and stripe tracker.** Shows the user's real rank (belt color plus stripes on the rank bar) and "N classes since your last stripe · date". "Edit belt" opens a panel with:
   - A two-tap promotion button ("Got my 2nd stripe", or "Promoted to blue belt" after 4 stripes). It logs the promotion with today's date and resets the count.
   - "Fix your rank": belt color and stripe controls for corrections. These do **not** log a promotion.
   - "Current rank since": a date input to set or backdate when the current rank was awarded.
3. **Journal tab: log a class.** Gi / No-gi toggle (remembered), date (defaults to today, future dates rejected), "What did you cover?", and "What worked, what to fix". Only the button tap is required.
4. **Journal tab: progress.**
   - Stats: classes logged, this week, and since last stripe.
   - A 12-week classes-per-week bar chart.
   - The 15 most recent classes, with two-tap Remove.
   - A Promotions list, also with two-tap Remove. Removing a promotion does not change the current rank.
5. **Game plan tab.** Flowcharts rendered vertically for mobile with the user's color coding:
   - teal = position/goal
   - blue = your move
   - pink hexagon = key detail
   - yellow = read their reaction

   The first five charts are **the user's own**: side control top, side control subs, side control defense (with an interactive IF checklist that lights up Sweep vs. Guard), top half guard, and Reverse De La Riva. Five **starter** charts follow: mount escapes, closed guard attacks, passing closed guard, back control, and back escape. These are general fundamentals, not the user's coach's wording. They are marked with a dashed picker pill and a "Starter chart · check the details with your coach" tag.

## Architecture notes

- **Routing**: hash-based, three tabs: `#cards` (the default and home page), `#journal` and `#flows`.
  - `fromHash()` returns one of those, or `cards` for anything else. That covers a bare URL (the PWA's `start_url`), `#home`, and old links from earlier versions (`#workout`, `#day1`, `#day2`, `#progress`, `#techniques`).
  - `render()` toggles a matching class on `<body>`. CSS shows the matching `.view` section (`#v-cards`, `#v-journal`, `#v-flows`).
  - Section ids deliberately don't match the hashes, so the browser never scroll-jumps to them. Tab changes scroll to the top.
- **Data**:
  - `BELTS`: belt colors, and their order for promotions.
  - `TECH`: technique groups for the Key details deck, with stable `id`s and an optional `flow` link.
  - `FLOWS`: flowchart data. Node kinds are `start`/`act`/`key`/`dec`/`result`, plus `fork` and `check` steps, and `starter: true` for non-user charts.
  - **Flashcard generation:** `buildCards()` builds `CARDS` from `FLOWS` and `TECH` at load; `DECKS` groups them.
    - Chart card ids are `<chartId>:<hash of path, ASK key and answer>`, so editing a chart resets only the cards whose content changed.
    - Each `ASK` entry has a `key`, which is the original question text and part of the id, so **never change it**. It also has a `q`, the text shown on the card, which can be reworded freely. That split is how the questions were reworded for ESL without resetting anyone's progress.
    - Key detail ids are `tech:<id>`.
    - Forks and checks must be the last step in a lane (true of every chart today); the generator skips anything else.
  - **Rounds:** the current round lives in memory only (`round`). Card scheduling is persisted.
  - **Card turn-over:** front and back share one grid cell (so the card keeps one height), and `.fc-inner` rotates 180°.
    - The turn is done in place by `flip()`, not by re-rendering, so the animation runs.
    - Some WebKit renderers ignore `backface-visibility` and show the back mirrored; headless WebKit does, which is how this was caught. So the faces also swap `visibility` at the halfway point. The `.25s` delay must stay half the `.5s` symmetric ease-in-out turn.
    - Don't put `opacity` on the card or its ancestors during the turn: it flattens the 3D.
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
  "cards": { "sc-subs:1x2k9a": { "b": 2, "d": 1765000000000 }, "tech:scissor": { "b": 0, "d": 1764547200000 } },
  "deck": "first",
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
- `cards`: card id → schedule. `b` is the Leitner box (0–5); `d` is the due date as local midnight. A missing key means the card is new.
- `deck`, `flow`: the selected flashcard deck and chart. `checks`: the IF-checklist state per chart lane.
- **Legacy keys** are left in place on phones that have them. Nothing reads them any more, and nothing deletes them.
  - From the kettlebell version: `day1-N`, `day2-N`, `day`, `history`, `progEx`.
  - From the short-lived technique checklist: `tech`, `techPos`.

All reads and writes are wrapped in try/catch; the app works (without saving) if storage is unavailable.

## Important: data does not carry over

`localStorage` is per origin. Anything the user logged in the original claude.ai artifact stays there. Once the app is hosted at a new URL, it starts fresh. The user chose no backups, so either accept the fresh start or (one time only, if they ask) write a small migration.

The same applies to the current home, `https://dirtbikejunkie.github.io`. **Keep the app on that origin.** The owner's site lives at `swahidi.dev` (repo `aboutme`), and `swahidi.dev/bjj` is only a short link that redirects here. Don't give this repo a custom domain, and don't turn `aboutme` into the `DirtBikeJunkie.github.io` user site (which would serve this app at `swahidi.dev/bjjstrength/` and redirect the old address there). Either move strands the phone's data at the old origin and breaks the installed home-screen app.

## Constraints and preferences

- Keep it a zero-build, single-file app unless there's a good reason to split it.
- No accounts, no backend, no backups, no export/import.
- Mobile-first; it's used one-handed at the gym.
- Keep the user's five flowcharts exactly as worded, with their color coding. Anything you add is a starter chart and must be labelled as one.
- The user is a beginner. Technique cues and starter charts stay at fundamentals level and defer to their coach.

## History

- The app began as a kettlebell strength plan: two single-bell days a week, animated stick figures, a rest timer, and workout progress charts. That whole section was removed in favour of the class journal, stripe tracker, technique checklist, and starter flowcharts.
- The technique checklist (Learned / Drilling / Hitting) was replaced by flashcards soon after. The user's real problem was recalling moves mid-roll, not tracking them. Its cues live on as the Key details deck.
- Old workout history is still in `localStorage` under `history`. If the user ever wants it back, it can be read from there.

## Suggested next steps

Done: PWA (manifest, service worker, self-hosted fonts), `navigator.storage.persist()`, and hosting on GitHub Pages.

1. Optional: let the user edit the game plan charts from inside the app. The flashcards would follow automatically.
2. Optional: a weekly class goal (the chart has no goal line yet; ask the user for their target rather than guessing).
