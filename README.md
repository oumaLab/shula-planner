# شعلة | Shu'la | Étincelle

A Moroccan daily planner in a single page: tasks, habits, goals, budget in dirhams and a journal. Available in Arabic, French and English.

## Run it

No install, no account, no build step.

1. Download `index.html`.
2. Open it in a browser (Chrome, Edge, Safari or Firefox), on a computer or a phone.

Opening the page needs an internet connection, because the styles, fonts and charts are loaded from a CDN. Everything you type is saved in your browser only.

On a phone, use the browser menu → **Add to Home Screen** to open it like an app.

## Features

**Free**
- Today: tasks, energy level, a daily proverb and a progress ring
- Habits with streaks, in a card view or the **Riad courtyard** view, where finished habits light lanterns and open blossoms
- Calendar with Gregorian and Hijri dates
- Quarterly goals and the **Vision Board** (لوحة أحلامك): dreams with a mood colour, a target quarter and a progress ring
- Monthly budget in DH, fixed bills, charts and a Dart (tontine) tracker
- Journal, 4 colour vibes, light/dark mode, RTL/LTR layout
- JSON export/import and a copy-paste backup

**Pro** (unlocked with a code)
- Smart payday split (50/30/20, parents' support, Eid and Ramadan prep)
- Savings for every Moroccan occasion
- Ramadan mode and khatma tracker
- Multiple Darts, WhatsApp Dart status, weekly Story recap, backup reminders

Pro codes are shared in the Instagram Stories of [@shula.app](https://www.instagram.com/shula.app/), or given after buying a Quarterly, Annual or Lifetime plan. There is no automatic charge. When a time-limited plan ends, Pro data stays viewable and exportable, and nothing is deleted.

## Privacy

- No account and no server: your data stays in your browser's storage on your device.
- Clearing your browser data or changing phone erases it. Use **Settings → Export** or **Copy backup** to keep a copy.

## For maintainers

The settings are in the `CONFIG` block near the top of the main script in `index.html`: plan prices, plan lengths, checkout links, the Instagram handle and the list of accepted codes.

- Codes are stored only as SHA-256 fingerprints. Never put a plaintext code in this repository.
- Codes are checked in the browser only, not by a server. `LICENSE_VERIFY_URL` is the hook for adding a server check later.
