# Up & Down the River scorekeeper
One of 13 card game apps that open on their own or from Card Night (porkupine0/card-night). The whole app is `index.html`: no build step. Live at https://porkupine0.github.io/Up-Down-the-River/, served from `main`.

## Shared code: don't edit it here
- **Claude helper** (between `ai:css:start` / `ai:js:start` and their `end` markers) is generated. Edit `source/claude/` in card-night, then run `node source/claude/ai-inject.js ../Up-Down-the-River source/claude/adapters/up-down-river.js` from there. This game's part is that adapter file. The model is set once, in `ai-module.js`.
- **Game history** (the `game history (shared module…)` block) is the same code in 12 games. This game's part is the `HX` object just above it. A fix to the shared block goes into every game.
- **Paused games** (between `pause:css:start` / `pause:js:start` and their `end` markers) is generated too. Edit `source/pause/` in card-night, then run `node source/pause/inject.js ../Up-Down-the-River source/pause/adapters/up-down-river.js` from there.

## House rules (scoring is in `totals`, with rounds from `buildPlan`)
- 2 to 7 players. Defaults: start at 7 cards, down to 0 and back up. A hit scores 10 + the bid, a miss scores 0.
- **Everyone bids at the same time** and the bids are recorded afterward, so there's no dealer hook. "Around the table" with the hook is an option.
- The zero round at the bottom is 1 card held on your forehead: you see everyone's card but your own.
- Trump and bid-vs-got show for every round.

## Rules that must hold
- Saved data: `river-scorekeeper-v1` for the game in progress, the History key, and `up-down-river-paused-v1` for paused games (whole saved games, not in backups). Old saves and backups must keep loading, so new fields are optional.
- Every key is shared with other apps on the same site. The Claude key lives in `cards-claude-key` and never goes into a backup.
- Card Night reads this game's History and saved game directly. Changing either format means changing card-night too.
- How to play is also what the Claude helper answers from. When a rule changes, change the guide with it.
- `sw.js` loads the page from the network first, so editing `index.html` needs no cache bump.

## What the group likes in every game
Fast entry with big taps, a dealer tracker, edit and undo, gaps to the leader and the next player up, fun stats and awards, and the screen staying on.

## Checking a change
There are no test files here. For pausing or saving, run `NODE_PATH=$(npm root -g) node source/pause/check.js ../Up-Down-the-River up-down-river` from card-night. For anything else, play a full game in Playwright at 390 px wide (`NODE_PATH=$(npm root -g)`, Chromium is preinstalled), check the score by hand, and check for page errors. Then push to `main`.
