# chess-practice

Count the checks, captures and legal moves in a chess position, to practise board vision.

A copy of [bescoto/chess-count-quiz](https://github.com/bescoto/chess-count-quiz) (BSD 2-Clause,
see `LICENSE`) with a mobile-friendly layout and a timer on/off switch on the main screen.

It is a plain static site with no build step. To run it locally: `python3 -m http.server`,
then open http://localhost:8000.

Positions where castling or en passant are available have been filtered out,
so don't include those moves in your counts.

Positions come from the [Lichess puzzle database](https://database.lichess.org/).
