![Sudoku solver: fills in a puzzle by trying, checking and backing up](docs/readme/banner.png)

A Python script that solves a 9×9 sudoku in about 60 lines, with no libraries. A school project from 2022.

## Run it

```bash
python3 main.py
```

It solves the puzzle at the top of `main.py`:

```
puzzle                 solution
7 8 0 4 0 0 1 2 0      7 8 5 4 3 9 1 2 6
6 0 0 0 7 5 0 0 9      6 1 2 8 7 5 3 4 9
0 0 0 6 0 1 0 7 8      4 9 3 6 2 1 5 7 8
0 0 7 0 4 0 2 6 0      8 5 7 9 4 3 2 6 1
0 0 1 0 5 0 9 3 0      2 6 1 7 5 8 9 3 4
9 0 4 0 6 0 0 0 5      9 3 4 1 6 2 7 8 5
0 7 0 3 0 0 0 1 2      5 7 8 3 9 4 6 1 2
1 2 0 0 0 7 4 0 0      1 2 6 5 8 7 4 9 3
0 4 9 2 0 6 0 0 7      3 4 9 2 1 6 8 5 7
```

To solve your own, change the list `x` and use `0` for empty cells. If there is no solution, it prints `bad table`.

## How it works

The method is called backtracking.

1. Go to the next empty cell and try the numbers 1 to 9.
2. Keep the first one that isn't already in the row, the column or the 3×3 box, then move on.
3. If a later cell has no number that fits, an earlier guess was wrong. Go back, clear it and try the next number.

`solve()` calls itself for each cell, so going back is just returning `False`.
