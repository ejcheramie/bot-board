# Bot Board

A single-file Kanban command board for multi-agent AI setups: one screen of what your bots need from you.

**Live demo:** https://bot-board-demo.ejcheramie.workers.dev (sample data; every button works in your browser only)

## Features

- Single `index.html` file with HTML, CSS and JavaScript. No build step, no dependencies.
- Five columns: Reminders, Waiting on me, In progress, Blocked, Done this week.
- Creation date on every card, top-left, in `mm/dd/yy` format.
- **24** button snoozes a card for 24 hours and moves it to the bottom of its column (muted, dashed, with a `SNOOZED 24H` tag).
- **X** button dismisses a card. Dismissed cards stay in the Hidden view, where you can restore them.
- Cards sort oldest to newest by default. The **Sort** toggle (`Oldest ↑` / `Newest ↓`) sits next to the Image size control.
- Auto / Light / Dark theme, plus text and icon size controls.
- Search, group filters, and a Today filter.
- Card drawer with details, next step, Mark done, Move to, notes, and restore.
- Snoozes, dismissals, moves and preferences are saved in the browser's `localStorage`.

In this starter, card actions stay in `localStorage` and nothing is sent anywhere. To have clicks reach your own bot, replace `sendAction()` with a `POST` to your bot's webhook.

## Quick start

1. Download or clone this repo.
2. Open `index.html` in your browser.
3. Edit the `BOARD` JSON block near the top of `index.html` and replace the sample cards with your own. Each card needs a stable `id`, a `bot`, a `group`, a `col`, a `title`, and a `created` date.
4. Optional: host it for free on Cloudflare Workers as a static page, for example with `npx wrangler deploy` pointing at a small Worker that serves `index.html`. Put it behind a password or Cloudflare Access if the cards are private.

The sample cards and bots are fictional.

## Also in this repo

- `board.html`: the earlier (November 2026) version of the board, with its setup skills in `skills/` and `routines/`.
- `LICENSE`: MIT.
