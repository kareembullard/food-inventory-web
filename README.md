# food-inventory-web

Live: [https://kareembullard.github.io/food-inventory-web/](https://kareembullard.github.io/food-inventory-web/)

Stock list with expiry tracking and a shopping-list mode.

## What it is

A static, single-file web app version of [food-inventory](https://github.com/kareembullard/food-inventory) (the original tkinter + SQLite desktop app). This public version:

- Stores items in your browser's `localStorage` instead of a shared SQLite database
- Ships pre-seeded with a small generic example inventory (rice, beans, olive oil, etc.) so the demo isn't empty on first load — **not real personal data**, since a food inventory has nothing meaningful to publish
- **Export/Import JSON** — download your inventory as a file, or load one back in. This is the intended way to use your *real* inventory: keep it local, never publish it
- Makes no network calls

## Features

- Add, edit, delete items; filter by category, low-stock, or expiring-soon
- **Expiry tracking**: set an expiry date per item; anything within 3 days (or already past) is flagged and highlighted in the table
- **Shopping List tab**: every low-stock item shows up as a checklist — check an item off as you buy it and it clears the low-stock flag automatically
- Export to JSON any time; import replaces the current inventory with the file's contents

## Run locally

Just open `index.html` in a browser — no build step, no server required.

## Screenshot

_(placeholder)_
