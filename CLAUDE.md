# CLS Vibe Coding Workshop Gallery — handoff

## What this is
A public showcase gallery for ~150 student web apps from a vibe coding workshop for the
School of Chemical and Life Sciences (CLS), Singapore Polytechnic. Students are diploma-level
(many aged 17–19). Owner: Jonathan Wu, lecturer. He prefers to be taught what changed and why,
in plain language. Explain changes briefly; don't assume coding knowledge.

Live site: https://jonwu95-web.github.io/CLS-Vibe-Coding-Workshop-Gallery/
Hosting: GitHub Pages, deployed from `main` / root. Changes go live 1–2 min after push.

## Files
```
index.html                 gallery page: all HTML, CSS and JS in this one file
apps.csv                   the submissions list, one row per app (the data source)
thumbnails/                screenshots, one per app, referenced by apps.csv
<DIPLOMA>_<Initials>_<AppName>.html   student apps, in the repo root
```

## How it works
`index.html` fetches `apps.csv` on load, parses it (custom CSV parser that handles quoted
commas and strips Excel's UTF-8 BOM), and renders one card per row. Features: text search,
diploma filter chips built automatically from the `diploma` column, "Showing X of Y" count,
and a fallback that shows the title's first two letters when a thumbnail is missing.
Cards open the student's app in a new tab.

## Data contract — do not break
`apps.csv` header, exactly: `file,title,team,diploma,description,thumbnail`
- `file` — student app file name in the repo root, e.g. `DOPT_JW_Direct_Opthalmoscopy_Simulator.html`
- `title` — app name shown on the card
- `team` — initials or team name (public site: never full names)
- `diploma` — code: DAPC, DBS, DFST, DOPT, DPCS, DCBE, DCSP
- `description` — one sentence, max ~100 characters
- `thumbnail` — file name inside `thumbnails/`, may be blank

The owner maintains `apps.csv` by hand or from a Tally form export
(form: https://tally.so/r/zEDRVk), so the column names and file layout must stay the same.
If a design change needs new data (e.g. award badges), add an optional column at the end
and keep the page working when it is blank.

## Constraints
- Keep everything in `index.html`: no build step, no frameworks, no npm. It must work as a
  plain static file on GitHub Pages.
- No external dependencies that could break (CDNs, web fonts are OK only with a system-font fallback).
- Never edit student app files or their names.
- Must scale to ~150 cards: keep `loading="lazy"` on images, keep filtering fast.
- Must work on phones (students will browse on phones) and on a classroom projector.
- Accessible: readable contrast, keyboard-usable filters and cards, alt text where meaningful.
- Escape all CSV values before inserting into HTML (the existing `esc()` function). The data
  comes from students.
- Opening `index.html` directly from disk fails (browsers block `fetch` on `file://`).
  Test with a local server, e.g. `python3 -m http.server`, then open http://localhost:8000.

## Current design (to be changed)
Neutral light grey background, white cards in a responsive grid (min 250px), 16:10 thumbnail
on top, red accent `#b5121b` used for the active filter chip and diploma tag, system font stack.
Colours are CSS variables at the top of the `<style>` block.

## Ideas the owner may ask for
Hero banner with workshop name and date; colour per diploma; a "featured" or awards row for
demo-day winners; card hover preview; QR code to the gallery for the projector; sort options;
dark mode.

## Before finishing any change
1. Serve locally and check: cards render, search and filters work, count updates, a missing
   thumbnail shows the fallback, cards open the app.
2. Check at phone width (~380px) and projector width (~1920px).
3. Commit with a clear message and push to `main`.
4. Tell the owner in a few lines what changed and how to tweak it himself (e.g. which CSS variable sets a colour).
