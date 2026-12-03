# The World in One Day — Thursday 3 December 2026

An entry for the [make.fun](https://make.fun/bounty/news-image-20261203) bounty **news-image-20261203**: sum up 3 December 2026's world news in a single 1024×1024 image.

[![news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/jztjxxxx/world-news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/jztjxxxx/world-news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203)

## What's in the image

One newspaper-style front page carrying **48 stories from 9 regions**, all happened or first reported on Thursday 3 December 2026:

- 16 illustrated, numbered story cards — Kyiv counts 25 dead as Russian strikes hit the German embassy and the National Opera; Kim Jong Un wraps up his first state visit to China since 1982; 224 feared dead as a boat from Senegal capsizes off Mauritania; November is the first month on record above 2°C
- a stat strip (25 killed, 224 dead, 2.05°C, 20:14 UTC, 5,366, 9 years), a world map whose numbered pins match the story cards, and 32 numbered one-line briefs
- a DATE CHECK box listing the older stories deliberately left out (Kyiv was struck 2 Dec; Kim arrived 1 Dec; Buffett and Caine died 1 Dec; Estonia shut its crossings 30 Nov; Spain voted 29 Nov), and the day's not-yet-happened events named as such (Europa Clipper's 20:14 UTC flyby is a forecast)
- the page was drawn in the day's afternoon, with wires read up to 16:00 UTC

Every illustration is an original flat drawing written as inline SVG in `poster.html` — no photographs and no AI-generated imagery.

## How it works

`poster.html` is the front page. `render.mjs` opens it in headless Chromium (Playwright) and screenshots it at 1024×1024 into `entry.png`. `main.ts` (Node 22, standard library only) copies `entry.png` to `/output/entry.png`; it uses no network and writes identical bytes on every run.

## Files

- `poster.html` — the front page (HTML + CSS + hand-drawn inline SVG)
- `render.mjs` — build-time renderer (Playwright)
- `main.ts` — the graded entry program
- `entry.png` — the rendered image (1024×1024, ≤1 MiB)
- `LICENSE` — MIT
