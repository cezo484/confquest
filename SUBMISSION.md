# ConfQuest Devpost submission draft

## Project name
ConfQuest

## Tagline
Collect six conference talk badges before the day ends.

## Category
Category 3: Event mini-game

## What it does
ConfQuest is a browser mini-game set on a tech conference floor. The player starts in the lobby with three minutes on the clock, walks into six rooms, answers one trivia question in each room, and collects a talk badge for every correct answer. The goal is to collect all six badges before the conference day ends.

The game shows time, badges, score, accuracy, a progress bar, and a badge shelf. A correct answer earns 100 points. Finishing all six badges adds one point for each second left. Wrong answers do not remove badges; the room can be tried again.

## How it works
The player moves with arrow keys or WASD. Touch controls are included for phones and tablets. Pressing E or tapping Enter Room opens the trivia question for the room under the player. The timer pauses while a question is open, so reading time does not punish the player.

## Built with
- HTML, CSS, and JavaScript
- Canvas for the conference floor
- Node.js standard library for the zero-dependency static server
- node:test for the offline test suite
- WebStorm inspection pass recorded in docs/JETBRAINS-REVIEW.md

## Architecture
The game rules live in `src/game.js` as a pure module with no DOM access. The browser page imports the same module for rendering and input. The tests import the same module for movement, room detection, question handling, timer behavior, win and loss states, and scoring. `serve.js` is a small Node.js static server with no dependencies.

## Testing
`npm test` runs 21 offline tests. The suite covers movement bounds, room detection, question opening rules, right and wrong answers, out-of-range answers, badge collection, win and loss states, timer behavior, and scoring.

## Methodology summary
The design keeps the loop short: walk, answer, earn a badge, move on. Six rooms fill a three-minute round without rushing the player. Rooms are open zones instead of walled collision areas, so movement stays simple and the next goal is always visible. Hard-coded questions keep the demo deterministic and fully offline.

## Demo notes
Run `node serve.js`, then open `http://localhost:8080`. A full round takes about two to three minutes. The demo video shows the start screen, room entry, a trivia question, badge progress, and the final score screen.

## Links to fill before submission
- Public repository URL: TODO after public repo push
- Demo video URL: TODO after YouTube upload
- Live demo URL: optional; local run instructions are in README.md

## Honest limitations
Questions are fixed, so repeat rounds use the same six questions. There is no account system, saved high score, sound, or multiplayer mode. JetBrains activation and the optional Junie step remain author-side steps because they require JetBrains account sign-in.
