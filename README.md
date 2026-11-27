*This activity has been created as part of the 42 curriculum by mkamamji, idakel-a.*

# A-Maze-ing

## Description

**A-Maze-ing** is a maze generator written in Python. It reads a configuration file, generates a maze (perfect or not), writes it to a file using a hexadecimal wall encoding, and displays it in the terminal.

**Goal:** build a clean, typed, reusable maze-generation tool, and package the generator as a standalone Python module that other projects can import.

**Overview:**

- The maze is a grid of cells. Each cell has up to four walls (North, East, South, West).
- Walls are consistent between neighbouring cells.
- The maze contains a visible "42" pattern made of fully closed cells (when the maze is large enough).
- An entry and an exit are placed on the grid, and the shortest path between them is computed.
- Generation is reproducible with a seed.
- The maze can be a *perfect* maze (exactly one path between any two cells) or not.

## Instructions

### Requirements

- Python 3.10 or later
- `pip`, `make`

### Installation

```bash
make install
```

This installs the project dependencies (and the linters: `flake8`, `mypy`).

### Execution

```bash
python3 a_maze_ing.py config.txt
# or
make run
```

### Other Makefile rules

| Rule         | Purpose                                                      |
|--------------|--------------------------------------------------------------|
| `make install` | Install dependencies                                       |
| `make run`     | Run the program with the default `config.txt`              |
| `make debug`   | Run the program with `pdb`                                 |
| `make lint`    | Run `flake8` and `mypy` with the required flags            |
| `make clean`   | Remove `__pycache__`, `.mypy_cache`, and other temp files  |

### Config file format

The config file is a plain text file with one `KEY=VALUE` pair per line. Lines starting with `#` are comments and are ignored.

| Key           | Required | Description                                  | Example                |
|---------------|----------|----------------------------------------------|------------------------|
| `WIDTH`       | yes      | Number of cells per row (positive integer)   | `WIDTH=20`             |
| `HEIGHT`      | yes      | Number of cells per column (positive integer)| `HEIGHT=15`            |
| `ENTRY`       | yes      | Entry cell as `x,y`                          | `ENTRY=0,0`            |
| `EXIT`        | yes      | Exit cell as `x,y`                           | `EXIT=19,14`           |
| `OUTPUT_FILE` | yes      | Path of the output file                      | `OUTPUT_FILE=maze.txt` |
| `PERFECT`     | yes      | `True` for a perfect maze, `False` otherwise | `PERFECT=True`         |
| `SEED`        | no       | Integer seed for reproducible generation     | `SEED=42`              |

Example `config.txt`:

```
# A-Maze-ing configuration
WIDTH=20
HEIGHT=15
ENTRY=0,0
EXIT=19,14
OUTPUT_FILE=maze.txt
PERFECT=True
SEED=42
```

Validation rules:

- Every required key must be present and well formed.
- `ENTRY` and `EXIT` must be inside the grid, and must be different.
- `ENTRY` and `EXIT` must not fall on the "42" pattern.
- On invalid input the program prints a clear error message and exits without a crash (no raw traceback).

### Output file format

The output file contains:

1. One line per row of the maze. Each cell is one hexadecimal digit, where each bit says whether a wall is closed (`1`) or open (`0`):

   | Bit | Direction |
   |-----|-----------|
   | 0 (LSB) | North |
   | 1       | East  |
   | 2       | South |
   | 3       | West  |

   Example: `3` = `0011` = walls on North and East; `A` = `1010` = walls on East and West.

2. An empty line.
3. The entry coordinates, the exit coordinates, then the shortest path from entry to exit as a string of `N`, `E`, `S`, `W` letters. Each of these is on its own line, and every line ends with `\n`.

### Interactive display

The terminal display lets the user:

- re-generate a new maze;
- show / hide the shortest path from entry to exit;
- change the colour of the walls;
- quit.

## Maze generation algorithm

**Chosen algorithm:** (randomised depth-first search Itertaively).

**How it works:**

1. Start from a cell, mark it as visited.
2. Pick a random unvisited neighbour, remove the wall between the two cells, and move to it.
3. If there is no unvisited neighbour, backtrack to the previous cell.
4. Stop when every cell has been visited.

The cells that belong to the "42" pattern are marked as already visited and kept closed, so the algorithm never carves through them.

**Why we chose it:**

- It is simple to implement, to type, and to test.
- It creates long winding corridors, which makes the shortest path interesting to display.
- For `PERFECT=False`, a few extra walls are removed afterwards. We make sure this never creates open areas larger than 2x3 cells.
- It runs in O(width x height) time.

The shortest path between entry and exit is found with a breadth-first search (BFS).

## Reusable code

The maze generator is packaged as a standalone module (`mazegen`) that can be installed with `pip` from the wheel built at the root of the repository (`mazegen-*.whl` or `mazegen-*.tar.gz`).

**Reusable parts:**

- `MazeGenerator` class: generates a maze from a size, a seed, and the `perfect` flag.
- Access to the maze structure (cells and their walls).
- Access to a solution (shortest path from any entry to any exit).

**Basic usage:**

```python
from mazegen import MazeGenerator

gen = MazeGenerator(width=20, height=15, seed=42, perfect=True)
gen.generate()

maze = gen.maze                       # grid of cells with their walls
path = gen.solve((0, 0), (19, 14))    # shortest path as a list of N/E/S/W moves
```

**Build the package:**

```bash
python3 -m build
pip install dist/mazegen-*.whl
```

The configuration parser, the output writer, and the terminal display are separate from the generator, so they can be replaced or reused independently.

## Team and project management

### Roles

- **mkamamji:** read_config.py, non-perfect maze generation idea, Makefile , re designing the work and fixing mypy and flake8 issues, creating the visualization of the maze
- **idakel-a:** perfect maze generation idea, a_maze_ing.py, gen_output_file.py, shortest_path.py, create the wheel exporter

### Planning

- **Anticipated planning:** TODO (for example: week 1 - parsing and data structures; week 2 - generation and "42" pattern; week 3 - solver and display; week 4 - tests, packaging, README)
    we have studied the algorithms for like 7 days , we then split the job and works on everything from absolute scratch
      each of one was set to do the best he can do, at the end of our beautiful journey, we ended up with this project and we hope that it'll bring your attention !

### What worked well

- We believe that we did a great job , handling errors , generating a maze with a creative design .

### What could be improved
- We think that we can do a better job , by adding animation to the shortest path, handling the size of the maze while zooming to the full case .

### Tools used

- Git and a remote repository for version control and code review
- `flake8` and `mypy` for style and static typing
- `pytest` for unit tests (optional but recommended)
- `lazyvim` for better coding experience
- `xournal++` for drawing the visualizations of the work

## Advanced features

## Resources

### Classic references
- [Maze generation algorithm - Wikipedia](https://en.wikipedia.org/wiki/Maze_generation_algorithm)
- [Mazes for Programmers - Jamis Buck](https://pragprog.com/titles/jbmaze/mazes-for-programmers/)
- [Maze generation: Recursive backtracking - Jamis Buck](https://weblog.jamisbuck.org/2010/12/27/maze-generation-recursive-backtracking)
- [Breadth-first search - Wikipedia](https://en.wikipedia.org/wiki/Breadth-first_search)
- [Python documentation](https://docs.python.org/3/)
- [Python Packaging User Guide](https://packaging.python.org/)

### Use of AI

AI tools were used as an assistant, and a READMER generator only, everytihng was totatlly written in hand EXCEPT SOME WORK AT THE END not as a replacement for understanding the code. Everything generated was reviewed, tested, and could be explained by both team members.
