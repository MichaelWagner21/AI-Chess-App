# Chess Puzzle App Roadmap

Each milestone ends with a working version that can be opened in a browser and tested. Check off the items as they are completed.

## Milestone 1 - One playable puzzle

**Browser result:** Open the app and solve one puzzle sourced from a small sample row of `lichess_db_puzzle.csv`.

- [x] Show a chessboard with the puzzle position and whose turn it is.
- [x] Let the player move a piece on the board.
- [x] Accept the correct move and show a clear success state.
- [x] For an incorrect move, keep the puzzle active so the player can retry.
- [x] Verify the full flow in a browser using the bundled sample puzzle data.

## Milestone 2 - Solve a sequence

**Browser result:** Open a multi-move puzzle, enter the full solution on the board, and see the opponent's replies between the player's moves.

- [x] Read the complete move sequence for a puzzle from the CSV data.
- [x] Check each player move against the expected solution.
- [x] Automatically play the opponent's reply after each correct player move.
- [x] Allow a retry after a wrong move without advancing the sequence.
- [x] Show a completion state only after the entire line is solved.
- [x] Verify a puzzle with multiple player moves in a browser.

## Milestone 3 - Move through a small puzzle set

**Browser result:** Solve multiple puzzles one after another from a small local CSV sample.

- [x] Load more than one puzzle row from the CSV sample.
- [x] Provide a "Next puzzle" action after a puzzle is completed.
- [x] Reset the board and puzzle progress when the next puzzle loads.
- [x] Show useful feedback if puzzle data cannot be read or is malformed.
- [x] Verify that several puzzles can be completed in sequence in a browser.

## Milestone 4 - Play a bundled 100-puzzle set

**Browser result:** Open the app and solve puzzles from a bundled 100-puzzle set in a randomized order.

- [x] Sample 100 valid puzzle rows from the local Lichess export and bundle them in the app.
- [x] Shuffle the bundled puzzles on each app start and advance through the set with the existing next-puzzle action.
- [x] Remove the full CSV import controls while keeping the existing solve and retry behavior.
- [x] Verify the 100-puzzle flow in a browser.

## CSV details to account for

The Lichess export is standard CSV with these columns: `PuzzleId`, `FEN`, `Moves`, `Rating`, `RatingDeviation`, `Popularity`, `NbPlays`, `Themes`, `GameUrl`, `OpeningTags`, and `DailyDate`. `Moves` contains UCI moves. The FEN is the position before the opponent's setup move: apply the first move in `Moves` to prepare the board shown to the player; the second move begins the player's solution. See the [official Lichess puzzle database format](https://database.lichess.org/#puzzles).

## Out of scope for the first version

- [ ] Puzzle difficulty selection (can be considered after the initial version).

## Milestone 5 - Track clean solving streaks

**Browser result:** See current and personal-best consecutive puzzle counts, with only puzzles solved without a wrong move counting toward the streak.

- [x] Show current and personal-best streaks in the puzzle panel.
- [x] Reset the current streak on a wrong move; keep retrying the puzzle available.
- [x] Increment after completing a puzzle with no wrong moves.
- [x] Save streaks in browser local storage.
- [ ] Verify behavior in a browser, including reload persistence.
- [ ] Publish the update with GitHub Pages.

## Milestone 6 - Add hint and solution controls

- [x] Hint highlights the source square for the next solution move until a move is made.
- [x] Solution displays and plays the next player move through the existing reply flow.
- [x] Clear the solution move highlight when the opponent replies.
- [x] Reset the current streak on help use and exclude that puzzle from streak credit.
- [x] Verify hint and solution behavior in the browser.
