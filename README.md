# Tic Tac Toe

A two-player Tic Tac Toe game in a single HTML file — no frameworks, no build step, no dependencies.

Two players take turns on the same screen. The game checks for a winner or a tie after every move, announces the result, and resets the board for the next round.

## Play

Open `index.html` in any browser, or serve it:

```bash
git clone https://github.com/Alex0775edu/ADITYA-KUMAR-RAJAK.git
cd ADITYA-KUMAR-RAJAK
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## How it works

- A 3×3 grid is built from a `board` array of nine cells.
- `handleCellClick` places the current player's mark, then calls `checkWinner`.
- `checkWinner` tests the eight winning lines (three rows, three columns, two diagonals).
- On a win or a full board the game shows the result and calls `resetGame`.

## Tech stack

HTML5, CSS3 (grid layout), vanilla JavaScript.

## Files

```
index.html    # markup, styles and game logic
```

## Author

**Aditya Kumar** — Computer Science student and founder of SkillSum Innovations.

- GitHub: [@Alex0775edu](https://github.com/Alex0775edu)
- LinkedIn: [aditya-kumar-cse](https://www.linkedin.com/in/aditya-kumar-cse/)
- Email: aaditya0775@gmail.com
- Website: [skillsum.in](https://skillsum.in)
