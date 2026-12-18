# Three in Bloom

A botanical tic tac toe game with a computer opponent, move history and the option to rewind a turn.

**React · TypeScript · Minimax · Vitest**

![A local game after four moves with botanical X and O symbols and a turn history](preview.jpg)

How do you undo a move without losing the history of the game? I used a list of moves to reconstruct the board. Rewinding adds a new event, so the earlier moves remain available.

Play both sides locally or challenge the computer. Ten game tests passed, including checks for wins, draws, rewinds and whether the minimax opponent can lose against any sequence of legal moves.

## Run locally

Use Node.js 24 and npm. From the project folder run

```sh
npm ci
npm run dev
```

Open the local address shown in the terminal. Run `npm run build` to check the production build.

Run npm exec -- vitest run src/game/engine.test.ts to repeat the engine tests. Online play requires your own Firebase configuration, Google authentication and Firestore rules. The engine tests cover local play.

Sue Fernandez Rivera · DevFest 2026 · Built with Google AI Studio
