# chess-practice

Count the checks, captures and legal moves in a chess position, to practise board vision.

A copy of [bescoto/chess-count-quiz](https://github.com/bescoto/chess-count-quiz) (BSD 2-Clause,
see `LICENSE`) with a mobile-friendly layout and a timer on/off switch on the main screen.

Tick "Start easy, get harder" in Settings to begin with sparse positions and move up one of
20 levels each time you solve one. Difficulty is the number of pieces plus the number of legal
moves for both sides, stored as `complexity` in `lichess-puzzles/selected_weights.json`.

It is a plain static site with no build step. To run it locally: `python3 -m http.server`,
then open http://localhost:8000.

Positions where castling or en passant are available have been filtered out,
so don't include those moves in your counts.

Positions come from the [Lichess puzzle database](https://database.lichess.org/).
