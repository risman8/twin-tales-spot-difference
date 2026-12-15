# Twin Tales — Spot the Difference

A spot-the-difference game in a single HTML file. Two near-identical illustrated
scenes sit side by side; click every difference you can find before the clock
runs out.

![Harbor Morning](screenshots/1-harbor.jpg)

## Features

- **5 hand-built levels, 47 differences** — Harbor Morning, Cozy Bakery,
  Night Garden, Harvest Market, and Winter Cabin
- **Varied difference types** — missing objects, colour changes, moved items,
  resizes, flips, and count changes
- **Scoring with streaks** — consecutive finds build a streak multiplier;
  finishing a level with no misses earns a clean-card bonus
- **Hints** when you're stuck, a miss penalty when you guess wrong
- **Stars and progress** saved locally between sessions
- **Fully offline** — one self-contained file, no dependencies, no network calls

![Cozy Bakery](screenshots/2-bakery.jpg)
![Night Garden](screenshots/3-garden.jpg)
![Winter Cabin](screenshots/4-winter.jpg)

## How to play

Open `index.html` in any modern browser. That's it — no build step, no server.

Pick a level, then click (or tap) a difference in either panel. Found
differences are marked on both scenes, and the counter shows how many remain.
Keyboard: `H` for a hint, `R` to restart the level.

## Tech notes

- Vanilla JavaScript and inline SVG scenes, all in one `index.html`
- No frameworks, no external assets, no tracking
- Level progress and best stars persist in `localStorage`

## Credits

Built by Risman Nur Hakim with AI assistance, originally as an entry for a
make.fun game bounty (December 2026).

## License

MIT — see [LICENSE](LICENSE).
