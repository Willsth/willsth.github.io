# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal academic website for William Theodor Lehn-Schiøler, hosted via GitHub Pages. Static HTML/CSS with three small vanilla scripts — no framework, no bundler. The only build step is `scripts/build_publications.py`, which generates publication markup from YAML. The current design is **v2.0**, shown in every page footer (`.version`); bump it there and in the generator's `FOOTER` together.

## Development

Open any `.html` file directly in a browser, or use a local server (required for the `fetch` in the animation):

```bash
python3 -m http.server 8000
```

Deploy by pushing to `main` — GitHub Pages serves the site automatically.

## EEG trace animation

The traces behind the home hero and inner page headers use **real EEG data** from `eeg.edf`.

- `export_eeg.py` — Python/MNE script that picks the most alpha-rich 20-second segment, bandpass-filters (0.5–40 Hz), downsamples to 128 Hz, normalises per-channel, and writes `eeg_data.json`
- `eeg_data.json` — pre-exported data (15 channels × 2560 samples); committed to the repo so the site works without Python
- `eeg-animation.js` — fetches `eeg_data.json` once and draws on every `canvas.eeg-canvas` (sized to its positioned parent; `data-channels="N"` limits channels). Loops with a 1-second crossfade, time-based speed, stroke colour from the `--trace` CSS variable (via the canvas's computed `color`, so it follows light/dark and redraws on `themechange`), pauses offscreen, and draws a still frame under `prefers-reduced-motion`. The fade-in from the left is a CSS mask on `.eeg-canvas`

To re-export (e.g. after replacing `eeg.edf`):
```bash
pip install mne
python3 export_eeg.py
```

## Architecture

Multi-page site sharing a single stylesheet:

- `index.html` — home: hero with photo and EEG traces, About, News (latest five, then “All news →”), Research themes, Selected publications, BrainCapture `.feature` panel, Talks & media (latest two, then a link to `presentations.html`), Supervision. Hand-written **except** between the `<!-- BEGIN news -->`, `<!-- BEGIN selected-publications -->` and `<!-- BEGIN media -->` markers and their `<!-- END … -->`, which the generator replaces
- `publications.html` — **generated** by `scripts/build_publications.py` from `cv/publications.yaml` and `cv/metrics.json`; do not edit by hand. Opens with a Metrics section (stat tiles + citations-per-year column chart in plain HTML/CSS, bars in `--chart`, plus an easter egg: a quiet “Other metrics, if you must.” link in the source line opens a native `[popover]` card (`.egg`, no JS) with the other bibliometric indices — g, e, m, hI, i100, uncited, authors per paper, first-author share, and the Kardashian Index when `cv/profile.yaml` has `followers` — each with deliberately dry fine print and a pointer to DORA/the Leiden Manifesto), then papers grouped into "Preprints & under review" and "Peer-reviewed" `.pub-group`s, each paper an `li.pub` (year column, title, authors, venue + badges, `.chips` links including a **Cite** button, optional `.pub-figure` visual in a right-hand column, and full-width `.pub-player`/`.cite-panel` rows underneath). Cite panels hold an APA-style reference and BibTeX generated from the YAML
- `cv/profile.yaml` — hand-maintained numbers Scholar can't provide (follower count for the Kardashian Index)
- `presentations.html` — **generated** from `cv/media.yaml`: Talks & media (`.media-grid`, `id="talks"`) and Posters (`.section-wide` paper-style rows, `id="poster-<pdf name>"`, with PDF/Abstract/paper chips and the poster preview cropped to its top in the 360 px column, shown whole in the lightbox)
- `news.html` — **generated** from `cv/news.yaml`: every news item, one section per year; not in the nav (reached from the home page)
- `people.html` — **generated** from `cv/people.yaml` (the **People** nav tab): one `.section` per group (Students, PhDs & postdocs, Professors, Industry; empty groups are skipped), each person a `.person` in a `.people` grid with a circular avatar (`photo` from `media/people/`, square ~320 px, or their initials), name linked to `url`, else `linkedin`, else `scholar` (the others as small links), `role`, an automatic “N papers together” count when `author` matches a name in `publications.yaml`, and `relation` in a `.person-relation` card shown on hover or focus (people with a relation get `tabindex="0"` so taps and keyboards reach it). The YAML's `unsorted:` list (past coauthors not yet placed) is never rendered
- `cv/news.yaml` — single source for news, newest first; `text` is inline HTML. The home page shows the latest five (`HOME_NEWS` in the generator)
- `cv/media.yaml` — `media:` talks, films and features (newest first), each `youtube:`, a self-hosted `file:` or an external `link:` (e.g. IDA Play), the latter two with an optional `poster:` image; and `posters:` (title, authors, event, date, year, `pdf`, `image`, optional `abstract` and `paper`). Poster PDFs and their JPG previews live in `media/posters/` (render on white, since poster PDFs often have a transparent page; portrait previews 1200 px wide, landscape ones padded with white to 1600×1067 so the 3:2 crop shows the whole poster); keep PDFs to a few MB by downscaling oversized embedded photos. Kept out of `publications.yaml` because `update_citations.py` treats every top-level key there as a list of papers
- `media/` — site images and video (BC-1 product photo, NeurIPS steering clip in light and dark versions, AI Denmark feature). Re-encode before adding: photos ≤1080 px, videos 1080p H.264 with `-movflags +faststart` (~15 MB for 2 min); GitHub rejects files over 100 MB, so never commit raw camera/4K files
- `media.js` — click-to-load video: YouTube embeds (`a.video[data-yt]` facades, self-hosted `a.video[data-src]` posters, plain `a.video` links out to other video sites, and `a.chip[data-yt]` toggles that open a player under a paper, via youtube-nocookie); nothing loads from YouTube until clicked, and without JS they are plain links. Also toggles the Cite panels and their Copy buttons (Clipboard API, falling back to selecting the text), and opens paper figures in a `dialog.lightbox` (theme-matched version plus caption) and pauses autoplaying clips under reduced motion
- `theme.js` — light/dark switch, loaded in every page's `<head>` (so a saved choice applies before first paint) and driving the `.theme-toggle` button at the end of the nav. Follows the system unless the visitor picks the other theme, which sets `data-theme` on `<html>` and is remembered in `localStorage`; picking the system's own scheme again clears it. Fires `themechange` on `document`
- `stats.js` — visitor counts via GoatCounter (cookieless; dashboard at willsth.goatcounter.com), loaded with `defer` in every page's `<head>` (not the `projects.html` redirect stub). Opening any page with `#stats` marks that browser as the owner's: GoatCounter's `skipgc` flag stops counting its visits and a **Stats** link to `stats.html` is added to the footer links; `#nostats` undoes it
- `stats.html` + `stats-page.js` — private visitor dashboard (`noindex`, not in the nav, reached from the owner-only footer link). Asks once for a GoatCounter API key (Read statistics only), keeps it in `localStorage` (`gc-key`), and fetches straight from the GoatCounter API (CORS-open, 4 requests/s, so calls are queued): KPI tiles and a visitors column chart reusing the Metrics styles, then ranked `.rank-list`s of pages, sources, countries and devices, over 7 days / 30 days / 12 weeks / 12 months. API strings go in via `textContent` only (referrers are visitor-controlled)
- `fonts/` — self-hosted Inter and Source Serif 4 (latin subset woff2); no third-party font requests
- `students.html` — a guide to starting a supervised project: research areas (`.area-list`), a numbered `.steps-list` of how a project gets started, a `.checklist` of what to send in a first email, report template downloads, and mutual expectations. Deliberately does **not** list specific project topics.
- `cv.html` — web version of the CV (Experience, Education, Volunteer, Publications summary) with a download button for `cv.pdf`; keep its content in sync with `cv/cv.typ`
- `cv/cv.typ` — Typst source for the two-page `cv.pdf`; publications come from `cv/publications.yaml`. Rebuild with `typst compile --root . cv/cv.typ cv.pdf` and commit the PDF
- `cv/publications.yaml` — single source for publications (CV and web page). `venue` is the short CV form, `web_venue` the longer web form, `tag` an optional badge
- `scripts/build_publications.py` — writes `publications.html`, `presentations.html`, `news.html`, `people.html` and the marked blocks of `index.html`; it also owns the nav for generated pages (`NAV_LINKS`)
- `scripts/update_citations.py` — refreshes `citations` for peer-reviewed entries from Google Scholar via SerpAPI (needs `SERPAPI_KEY`); lists Scholar papers missing from the YAML but never adds them. Also writes `cv/metrics.json`: profile totals (citations, h-index, i10-index), citations per year, per-article counts (`articles`, needed for the g-, e- and hI-index), `updated` date, and a `history` entry whenever the totals change (for a future growth chart)
- `.github/workflows/update-publications.yml` — runs the updater every Monday (or manually from the Actions tab), and if counts changed rebuilds `publications.html`, `index.html` and `cv.pdf` and pushes (so it commits weekly, since `metrics.json` records the update date). Uses the `SERPAPI_KEY` repo secret
- `projects.html` — meta-refresh stub redirecting to `students.html` (keeps previously shared links working); do not add content here
- `templates/` — LaTeX and Typst student report templates linked from `students.html`; see `templates/README.md` for the expected filenames
- `style.css` — design tokens on `:root`, each colour a `light-dark(light, dark)` pair resolved by `color-scheme` (the system's, or the one `data-theme` pins); anything that can't use `light-dark()` (like `.only-light`/`.only-dark`) needs both a `prefers-color-scheme` rule guarded by `:root:not([data-theme="light"])` and a `:root[data-theme="dark"]` rule; every page shares the sticky `.site-nav`, a `.hero` or `.page-head` band, `.section` rows (label column + `.section-body`), and `.site-footer`. Paper lists (Papers, Selected publications) use `.section-wide`: label above, full-width list, and a fixed 360 px visual column on every paper so text and figures align

## Conventions

- Use the CSS variables, never raw colours (`--chart` is the data-mark colour, `#0b5c8c` light / `#3f97d6` dark, chosen to pass the dataviz palette checks against `--bg`): one accent (`--accent`, deep blue `#0b5c8c` light / `#7cb8e0` dark), neutrals `--text`/`--text-2`/`--text-3`/`--rule`, warm paper background `--bg`. No neon or secondary accent colours
- Type: `--serif` (Source Serif 4) for headings and venues, `--sans` (Inter) for everything else
- Nav and footer markup is duplicated in each hand-written page and in the generator's `NAV_LINKS`/`FOOTER`; change them everywhere at once, and set `aria-current="page"` on the current page's nav link
- New publications go in `cv/publications.yaml` (under `preprints` or `peer_reviewed`), then run `python3 scripts/build_publications.py` and rebuild `cv.pdf`; the generator renders `.pub-citations` for published work and `.pub-tag` for a type badge (Preprint, Abstract). Optional per-paper fields: `featured` + `summary` (home page), `figure` + `figure_poster` + `figure_caption` (one visual per paper, in a 360 px column to its right and enlarged with the caption on click: a 1200×800 image or short muted looping .mp4 under `media/` — prefer video over GIF — drawn on the page background; `figure_dark` + `figure_dark_poster` add a dark-theme version, toggled by `.only-light`/`.only-dark`), `video` (YouTube ID/URL), `pdf`, `code`, `project`, `poster`, `slides`, and `bib` (type: article | inproceedings | misc, plus journal/booktitle, volume, number, pages as `694--700`, doi, note) for the Cite panel — arXiv preprints need no `bib`
- Author lists bold the site owner: `<strong>W Lehn-Schiøler</strong>`
- Cards, section headings, and lists are shared across pages — reuse `.section`, `.section-title`, `.section-lead`, `.section-note`, `.card`/`.cards`, `.entries`, `.chips`, and `.btn` rather than adding page-specific styles
