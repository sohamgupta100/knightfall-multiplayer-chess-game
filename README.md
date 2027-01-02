# ♟ KnightFall Chess

A fully-featured, browser-based chess platform built as a **single HTML file** — no build step, no server, no installation. Open `chess.html` in any modern browser and play.

![KnightFall Chess](https://img.shields.io/badge/built%20with-HTML%20%2B%20CSS%20%2B%20JS-blue?style=flat-square) ![Engine](https://img.shields.io/badge/engine-Stockfish%2019%20Lite-green?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-orange?style=flat-square)

---

## Features

### 🎮 Two Game Modes

**1v1 Duel** — you choose how many devices you will play on:
- **Same device:** two players share one screen. Choose a time control, then play. Full move history, undo, board flip, draw offer.
- **Separate devices (online room):** each player uses their own device.
  - *Create room* — enter your name and pick a time control, and you get a unique 8-digit room code. You wait on a lobby screen ("Waiting for an opponent to join...").
  - *Join / search room* — enter your name, then the room code. A wrong code shows "This room does not exist. The room code might be invalid".
  - When someone enters a valid code, the host sees "**<name>** is requesting to join the room" and can **Approve** (the game starts for both) or **Deny** (the host returns to the lobby and the joiner is told "Host denied entry to the room!" and asked for a code again).
  - Network problems while joining show "Error joining the room. Please try again!".
  - Colours are assigned randomly. Moves, clocks, draw offers and time-outs sync live.
  - **Rematch:** after a game either player can ask for a rematch. If the other accepts, colours swap and a fresh game starts in the same room; if they decline, the asker is told.
  - **Leaving / closing the tab:** pressing Leave or closing the tab mid-game forfeits and the win goes to the opponent. If a player's connection simply drops, the opponent sees a 20-second countdown and is awarded the win if they don't come back.

**Tournament (Round-Robin)** — saved online, so it survives closing the browser
- 3–16 players. The organizer creates it (name, time control, Friendly/Competitive), shares the **8-digit tournament code**, and starts it when everyone has joined
- Players join with the code and their name, and get a **personal link** that brings them back to their seat from any device
- Everyone plays everyone once; matches are played **live** whenever the two players agree on a time. Tournaments can run for days or weeks
- Live standings (points, W/D/L) are worked out from the saved results
- Organizer tools: set a result for a no-show, withdraw a player who dropped out (their unfinished games go to their opponents), issue a new link to someone who lost theirs, delete the tournament

### ⚖ Friendly vs Competitive
The host chooses a mode next to the time control, for same-device duels, online duels and tournaments:

| Mode | Undo | Notes |
|---|---|---|
| **Friendly** | Allowed | On a shared screen either player can undo. In online duels and tournament rooms you can take back **your own last move**, and the take-back syncs to your opponent. Clocks are not rewound. |
| **Competitive** | Not available | No undo and no reset during the game. |

Defaults: Friendly for duels, Competitive for tournaments. Reset exists only on a shared screen in Friendly mode.

### ⏱ Time Controls
12 presets covering all classical formats:

| Category | Options |
|---|---|
| Bullet | 1 min · 2+1 |
| Blitz | 3 min · 3+2 · 5 min · 5+3 |
| Rapid | 10 min · 15+10 |
| Classical | 30 min · 60 min · 90+30 |
| Untimed | No clock |

Countdown timers shown next to each player's captured pieces. Active player glows cyan. Under 30 seconds turns red and pulses. Increment applied after each move. Time-out declares winner.

### 🤝 Draw Offer
- **Same device:** offer instantly shows accept/decline banner to the other side
- **Room games:** the offer is written to the game's Firebase room and the opponent sees it instantly
- Any move cancels a pending offer

### 👁 Spectating
Anyone can watch a live game by entering its **8-digit room code** (Home → **Spectate**, or 1v1 Duel → Separate devices → **Spectate**). Works for online duels and for tournament matches.
- Read-only: spectators can't move, premove, offer draws or rematch, and never see draw offers
- Live moves and **clocks**, result popups, and rematches are followed automatically
- Players see how many people are watching (👁 N watching)
- In tournaments every match has its own **match code** (shown in the hub next to a **Spectate** button), so people on other devices can watch too

### ⚡ Premove & dragging
- **Drag and drop** or click-click. Built on pointer events, so mouse, touch and pen all behave the same; the dragged piece follows the pointer and the square you'd drop on is highlighted
- **Premove** (online duels and tournament rooms): while it's your opponent's turn, pick one of your pieces and choose where it should go. It plays the moment they move, and is quietly dropped if it's no longer legal. Right-click, Esc, or clicking an empty square cancels it. One premove at a time.

### 📊 Game Review
After a game ends, press **Game Review** (in the result popup, or the button that stays in the sidebar) to have every move checked by **Stockfish 19 (Lite)**, running in your browser, no server needed.

- Each move is rated: ★ Best · !! Excellent · ! Good · ?! Inaccuracy · ? Mistake · ?? Blunder · 📖 Book (an early move that doesn't lose anything; there is no opening database). A checkmating move is always Best.
- **Accuracy** per player, an **eval bar**, a **best-move arrow** on the board, and the engine's suggested continuation
- Click any move, or use ← → ↑ ↓ on the keyboard, to step through the game
- The engine loads in the background when a game starts. If it can't start or stops responding, the review shows a clear message with **Try again**; it never spins forever. Closing the review and re-opening it always works.
- The engine files live in the [`engine/`](engine) folder (about 1.9 MB). If they are missing, the app falls back to downloading the same engine from a CDN.

### ♟ Move Navigation
- ⏮ ◀ ▶ ⏭ buttons in sidebar to step through any game move-by-move
- Clicking any move in the history list jumps directly to that position
- Board is read-only while reviewing; clocks pause
- Amber banner shown while in review mode
- Returning to live position resumes the clock

### 🎨 Visual Design
- **Dark gaming UI** — deep navy-black (`#0a0c12`) base, electric cyan accent, amber gold for rankings
- **chess.com-style board** — cream (`#EEEED2`) and green (`#769656`) squares, yellow last-move / selection highlights, soft dots for legal moves, a red glow on a king in check
- **Classic SVG pieces** — the familiar Staunton-style "Cburnett" set (see *Credits & licences*). Drawn as vector images, so they stay sharp at any board size and on high-DPI / retina screens
- Captured pieces are shown as small piece icons beside the board
- Knight favicon in the browser tab
- Fonts: Rajdhani (display) · Inter (body) · JetBrains Mono (data/moves)

### Other In-Game Features
- Click-to-move or drag-and-drop
- Valid move dots (empty squares) and rings (captures)
- Last-move highlight (amber)
- Check highlight (red king square)
- Captured pieces strip above and below board
- Board flip button (⇅) — works at any time, board fully functional in both orientations
- Undo (Friendly mode only, see Friendly vs Competitive)
- Reset button
- Responsive layout — stacks vertically on mobile

---

## Getting Started

### Play online (live)
The game is hosted on GitHub Pages:
```
https://sohamgupta100.github.io/kngihtfall-multiplayer-chess-game/chess.html
```

### Run locally
```bash
git clone https://github.com/sohamgupta100/kngihtfall-multiplayer-chess-game.git
cd kngihtfall-multiplayer-chess-game
# Open directly — Firebase works over file:// for the game itself
open chess.html
```


---

## Tech Stack

| Library | Version | Purpose |
|---|---|---|
| [chess.js](https://github.com/jhlywa/chess.js) | 0.10.3 | Move validation, check/checkmate/draw detection, FEN/PGN |
| [Stockfish](https://stockfishchess.org/) (via [Stockfish.js](https://github.com/nmrugg/stockfish.js)) | 19 Lite, single-threaded | Game Review engine (WebAssembly in a Web Worker, self-hosted in `engine/`) |
| [Firebase Realtime Database](https://firebase.google.com/products/realtime-database) | 10.12.0 | Real-time move sync, role claiming, draw offers, results across devices |
| HTML5 Canvas | Native | Board rendering, piece drawing, drag ghost, review arrows |
| [Rajdhani](https://fonts.google.com/specimen/Rajdhani) / [Inter](https://fonts.google.com/specimen/Inter) / [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) | via Google Fonts | Typography |

No framework. No bundler. No build step. Pure HTML + CSS + JavaScript.

---

## File Structure

```
knightfall-chess/
├── chess.html        ← The entire application (single file)
├── engine/           ← Stockfish 19 Lite (.js + .wasm, ~1.9 MB) used by Game Review, with its GPLv3 licence
├── README.md         ← This file
├── HANDOFF.md        ← Full iteration-by-iteration developer handoff log
├── .gitignore        ← Standard web project ignores
└── LICENSE           ← MIT License
```

---

## Browser Compatibility

| Browser | Status |
|---|---|
| Chrome / Edge 90+ | ✅ Full support |
| Firefox 90+ | ✅ Full support |
| Safari 15.4+ | ✅ Full support (`roundRect` required) |
| Mobile Chrome / Safari | ✅ Touch support (tap + drag) |

> Game Review uses the single-threaded Stockfish build, which needs no special server headers, so it works on GitHub Pages and from `npx serve .`. (Opening `chess.html` straight from disk can block Web Workers in some browsers; use a local server if the review says the engine could not start.)

---

## How Tournament Mode Works

1. **Organizer:** Home → **Tournament** → **Create tournament**. Enter a name, pick a time control (for example 10+5 or 30 min) and Friendly or Competitive, then create it. You get an 8-digit code and a **personal link**.
2. **Players:** Tournament → **Join with a code**. Enter the code and a name (names must be unique). You also get a personal link. It is remembered on this device and listed under *My tournaments*.
3. **Start:** with at least 3 players, the organizer presses **Start**. The round-robin schedule is created and nobody else can join.
4. **Play:** open the **Matches** tab and press *Open match* for one of your games. Your opponent's tab shows "⚡ *name* is waiting — join now". Agree a time in your own group chat and play live. Each match has its own code so other people can **Spectate**.
5. **Results** are saved automatically when a game ends and the **Standings** update for everybody.
6. **Coming back later:** reopen the site and choose the tournament under *My tournaments*, or open your personal link. On a new device the link is all you need.

**Things worth knowing**
- A game that is under way can be resumed after closing the browser. The clocks run in real time (the time you are away counts), so finish a game you start. If a player's time runs out while nobody is online, the game is settled as a loss on time the next time anyone opens the tournament.
- If someone doesn't show up, the organizer can set the result. If someone drops out, the organizer can withdraw them.
- Your personal link is like a password: anyone who has it can play as you. If you lose it, the organizer can issue a new one (the old one stops working).
- **Security note:** there is no server, so personal links are about convenience ("log me back in as me"), not strong security. Only a hash of your token is stored online. Someone determined, with access to the database, could still tamper with data. Real accounts (Firebase Authentication) plus database rules can close that gap later.

---

## Scoring (WCC Standard)

| Result | Points |
|---|---|
| Win | 1 |
| Draw | 0.5 |
| Loss | 0 |

Tiebreaker order: Points → Wins → Name (alphabetical).

---

## Contributing

Pull requests welcome. Since everything is a single HTML file, the best way to work on it is:

1. Fork the repo
2. Open `chess.html` in a browser with DevTools
3. Make changes directly, test in browser
4. Submit a PR with a description of what changed and why

Please update `HANDOFF.md` with a new iteration entry for any significant change.

---

## License

MIT — see [LICENSE](LICENSE).

---

## Credits & licences
- The project's own code is MIT-licensed (see [LICENSE](LICENSE)).
- **Piece artwork** (the 12 SVGs embedded in `chess.html`, in the `PIECE_SVG` object) is the *Cburnett* set by Colin M.L. Burnett. [Lichess lists it as GPLv2+](https://github.com/lichess-org/lila/blob/master/COPYING.md), which is a copyleft licence, so those images keep their own licence rather than MIT. If you need a permissively licensed repo, swap them for another set, for example [Chessnut](https://github.com/LexLuengas/chessnut-pieces) (Apache 2.0): replace the `PIECE_SVG` entries (keys `wK wQ wR wB wN wP bK bQ bR bB bN bP`) and nothing else needs to change.
- The board colours and general look are inspired by chess.com's default theme; no chess.com assets are used.

## Acknowledgements

- [chess.js](https://github.com/jhlywa/chess.js) by Jeff Hlywa — rock-solid chess logic library
- [Stockfish](https://stockfishchess.org/) and [Stockfish.js](https://github.com/nmrugg/stockfish.js) (Chess.com's in-browser port) — the engine behind Game Review
- Move classification formula inspired by [chess.com](https://www.chess.com) and [Lichess](https://lichess.org) accuracy systems
- Chess pieces: the "Cburnett" set by [Colin M.L. Burnett](https://en.wikipedia.org/wiki/User:Cburnett), via Lichess (see *Credits & licences* below)
