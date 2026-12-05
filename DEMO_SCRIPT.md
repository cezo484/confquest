# ConfQuest demo script

Target length: under 3 minutes. Format: 1920x1080, English captions, original generated music.

## Storyboard
1. Hook: ConfQuest title over the real start screen. Caption: "A three-minute conference floor game."
2. Problem: event games need a clear goal fast. Caption: "Walk the floor. Answer one question per room."
3. Gameplay: player inside Keynote Hall. Caption: "Enter a room to take its trivia question."
4. Question: Web Room question panel. Caption: "A correct answer earns the room badge."
5. Progress: three badges collected, score 300, accuracy 100%. Caption: "Progress, score, and accuracy stay visible."
6. Win: final screen with all six badges. Caption: "Collect all six badges before the day ends."
7. Close: architecture and tests. Caption: "Pure game logic, zero dependencies, 21 passing tests."

## Narration text
ConfQuest turns a conference floor into a three-minute badge hunt. Walk into a room, answer one trivia question, and earn its badge. The HUD tracks time, score, accuracy, and badge progress. Finish all six rooms before the day ends. The game logic is a pure JavaScript module shared by the browser page and the test suite. It runs with Node.js and no dependencies, and all 21 tests pass.

## Backup plan
If video upload fails, use the screenshots in `assets/` and run `node serve.js` locally. Demo states are available with `?demo=play`, `?demo=question`, `?demo=progress`, and `?demo=win`.
