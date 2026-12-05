# ConfQuest test report

## Command
`npm test`

## Latest result
21 tests passed, 0 failed on 4 Dec 2026 after the submission-readiness UI update.

## Coverage
- New game starts centered with no badges and full time.
- Movement clamps on all four floor edges.
- Room detection finds rooms and returns null in the hallway.
- Questions open only inside uncollected rooms.
- A second question cannot open while one is already open.
- Right answers collect badges.
- Wrong and out-of-range answers collect no badge.
- Collected rooms cannot be entered again.
- Closing a question clears it without a badge.
- Six badges win the game.
- Timer reaches zero, loses the game, and closes open questions.
- Score is 100 per badge plus leftover time only on a win.
- Every room has four options and a valid answer index.
- Time formatting is checked.

## Manual browser checks
Screenshots were captured from the local server for start, play, question, progress, and win states. The progress state shows 3 of 6 badges, score 300, accuracy 100%, progress bar, badge shelf, room check marks, and the player marker.
