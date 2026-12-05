# ConfQuest architecture

## Components
- `src/game.js`: pure game logic. Holds floor size, room definitions, questions, player movement, room detection, question state, timer, score, and time formatting.
- `web/index.html`: browser UI. Renders the canvas floor, HUD, progress bar, badge shelf, question panel, start screen, end screen, keyboard input, and touch controls.
- `serve.js`: zero-dependency Node.js static server. Serves the project root so the page can import `src/game.js`.
- `test/game.test.js`: node:test suite for the pure logic module.

## Data flow
1. The page creates a game state with `createGame()`.
2. Keyboard or touch input calls `movePlayer()`.
3. The page checks `roomAt()` for hints.
4. Enter Room calls `tryEnterRoom()`.
5. Answer buttons call `answerQuestion()`.
6. The animation loop calls `tick()` only while no question is open.
7. The HUD reads `score()` and `formatTime()` after state changes.

## Design choices
- No dependencies, no build step, no account, no network calls during play.
- One logic module is shared by the page and tests.
- Rooms are open zones; entering a room is a deliberate key press or tap.
- The timer pauses during questions to keep reading time fair.
- Demo query states (`?demo=play`, `?demo=question`, `?demo=progress`, `?demo=win`) exist for reproducible screenshots and video capture.
