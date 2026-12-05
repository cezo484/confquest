# ConfQuest security notes

ConfQuest is a local browser game. It has no accounts, no passwords, no payments, no wallet actions, no analytics, and no network calls during play.

## Review points
- No secrets are stored in the repository.
- No user input is sent to a server.
- The static server only serves files from the project directory.
- Game state stays in memory in the browser tab.
- Questions and answers are public game content, not protected data.

## Limits
This is a hackathon mini-game, not a production service. If it were hosted publicly, the static server should sit behind normal hosting controls and the game should remain read-only unless accounts or scores are added later.
