# Twin Lanterns — Spot the Difference

Entry for the make.fun bounty "Make the best spot the difference game"
https://make.fun/bounty/best-spot-the-difference-game-20261215-0400
($100 USDC / 50 places paid. Opens 2026-12-15 04:00 UTC, ends
2026-12-16 04:00 UTC.)

## Play
Open `game/index.html` in a desktop browser. Fully offline, no network
requests, no libraries — plain HTML/CSS/JavaScript with inline SVG art.

Two near-identical harbour paintings sit side by side. Click a difference
on either picture to ring it in red on both. Each of the 3 scenes
(Harbour at Dusk, Pine Cabin Morning, Lantern Market Night) hides
12 differences: sun/moon colour, an extra cloud, bird count, lighthouse
stripes, lamp glow, sail colour, a boat flag, a missing barrel, a cat on
the dock, a lit lantern, a window light and a puddle. The HUD counts how
many differences remain, with a timer, score (+100 per find, time bonus on
completion), a hint button (-50, reveals one), a +5 second wrong-click
penalty, progress dots and scene progression.

All art, code and names are original, written for this entry.

## Layout
- `main.ts` — hand-in program (Node 22+): copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json` with
  the vendored make.fun library.
  Run: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged.
- `game/index.html` — the complete playable game (single file).
- `screenshots/` — 4 renders of the game's own SVG scene code with found
  differences ringed and several still unfound.
- `transcripts/` — build-session notes (see that folder's README).

MIT licensed — see `LICENSE`.
