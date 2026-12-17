# Cube Quake: Glasses Edition

Status: v6 prototype, Dec 16, 2026. Instructions now live on a start screen inside the 600x600 display (logo, title, By: 13_Chris, how to play, QUAKE meter rule, controls) and the game does not start until a tap, pinch, or Enter. Nothing instructional sits on screen during play. Pressing H, or tapping the logo during a run, brings the instructions back as a pause overlay, and the run resumes where it left off. The old hint line under the game is gone entirely. Earlier: v5 prototype, Dec 16, 2026, with synthesized audio added at Chris's ask. v1 through v4 had NO audio at all. All sounds are generated live with WebAudio, no sound files, so the single file stays self-contained: pickup click, placement thock, line clear arpeggio that climbs in pitch with your combo, a low buzz for NOT PLACED and BLOCKED errors, a deep rumble for Quake Save, and a descending game over sting. Sound state shows top right (SOUND ON / OFF), tap that corner or press M to toggle, choice is remembered. Earlier: v4 added line clear effects (white flash, particle bursts in the cleared blocks' own colors, shockwave ring on multi-line clears and Quake Save). v3 prototype, Dec 16, 2026. v1 built same day; Chris flagged the drag and spacing felt too far for hand control. v2 relative drag made it worse in browser testing: his video showed the cursor down at the tray while the piece sat up on the board, and a plain click auto placed the piece. v3 fixes both (see Controls), and adds the Athymia Studios logo (embedded in the file, top left during play, larger on the game over screen) plus "By: 13_Chris" in the footer and on the game over screen. Awaiting Chris's playtest, which gates every next step.

File: `cube-quake-glasses.html`, one self-contained HTML file, no dependencies. Open it in any browser, or in Meta's Chrome simulator for the Ray-Ban Display. Later: host the same file at a public HTTPS URL for loading on glasses in Developer Mode.

Scope v1: Classic mode only. No Adventure, shop, themes, or quests. Local best score only.

Built for the 600x600 additive display: pure black background (black falls away on the glasses), bright neon blocks in Chris's brand colors (neon green, neon pink, cyan, plus yellow, purple, orange piece colors).

Mechanics in v1:
- Dark navy 8x8 board, bottom 2 rows marked as the cracked quake zone
- Tray of 3 with absolute drag (v3): the piece follows the pointer exactly, centered on it at full board size, so the cursor sits inside the piece, never far away from it. Ghost preview on the board turns red when the spot is invalid
- No auto place (v3): a piece only places when you release it over a valid board spot. Releasing anywhere else errors: NOT PLACED in red, the tray slot flashes red, screen shakes, and the piece goes back unused. Releasing over the board on a blocked spot errors as BLOCKED. A plain click on a tray piece can never place it
- Layout tightened in v2 and kept: tray pulled up close under the Quake meter, header compressed
- D-pad controls: Arrow Keys move, Enter or Space selects and places, Escape cancels, Q fires Quake Save
- Full rows and columns clear
- Scoring: 1 point per cell placed, line clears pay 10 x lines squared, times the combo multiplier
- Combo builds on back to back clears and resets on a non-clearing placement, with GOOD, BIG, HUGE, MASSIVE, INSANE callouts
- QUAKE meter: 7 segments, charges 1 per line cleared. When full, fire it to clear the bottom 2 rows. It cannot be wasted: firing with empty bottom rows does nothing and keeps the meter
- Aftershock screen shake every 5 lines, bigger shake on multi-line clears and Quake Save
- Clear effects (v4): cleared cells flash white and fade, every cleared block bursts into glowing particles in its own color with a little gravity, multi-line clears and Quake Save also fire an expanding neon pink shockwave ring from board center. Effects are pure canvas, no assets, and read well on the additive display since they are bright on black
- Piece set: 55 variants, including tetrominoes, skew and mirror skew, C pentomino and reverse C, solid 2x3 rectangle, big corner, L shapes, and a rare 3x3
- Dealer rerolls a fresh tray if none of the 3 pieces fits anywhere
- Game over when no tray piece fits, unless a charged Quake Save can save the run. Results show score, best, lines, best combo, and Quake Saves

Verified Dec 16, 2026: JavaScript syntax check passed, and headless smoke tests passed for board setup, tray of 3, placement scoring, row clear, meter charge, Quake Save clearing exactly the bottom 2 rows, the v3 drag grid (piece center within half a cell of the pointer, tray position is not over the board), and the v3 fail path (a click without placing scores nothing, uses nothing, and fires the NOT PLACED error state). Logo embedding verified in the same test. Not yet playtested by Chris.
