# 2048

This is the 2048 tile puzzle, playable in a terminal and written in C++17. You can pick any board size, slide tiles in four directions, and keep track of your score, all from the keyboard. I used it to focus on some core systems programming topics: managing memory by hand, designing algorithms, keeping modules cleanly separated, and dealing with platform-specific console input and output.

## Overview

The goal is to combine matching tiles into bigger and bigger ones. Every move slides all the tiles in one direction. When two equal tiles collide, they merge into their sum, and that value is added to your score. After each move that changes the board, a new tile appears in an empty spot. The game is over when there are no moves left.

The board doesn't have to be 4 × 4, or even square. You choose the number of rows and columns. Reaching 2048 doesn't end the game either, so you can keep going for as long as you have a legal move.

## Technical Features

- **C++17 game engine:** Board management, movement, input, rendering and game state are split into reusable functions.
- **Dynamic memory allocation:** The board lives in one contiguous block on the heap, which is explicitly allocated, resized and freed.
- **Row-major grid:** Pointer arithmetic turns a (row, column) pair into an offset in a one-dimensional array.
- **One movement routine:** Up, down, left and right all use the same code, with signed strides and a different starting point for each direction.
- **Merge tracking:** A temporary STL container stops a tile from merging twice in one move.
- **Game-state checks:** The game detects whether a move did anything, whether there's still empty space, whether matching tiles are neighbors, and whether it's over.
- **Windows console support:** Keys are read one character at a time, with UTF-8 output and virtual terminal processing for ANSI colors.
- **Defensive programming:** Input and dimensions are validated, allocation failures are handled, and cell access is bounds-checked.

## Technology Stack

| Technology | What it's used for |
|---|---|
| C++17 | Game logic, data structures and algorithms |
| C++ Standard Library (STL) | Temporary merge state, initialization and search |
| Microsoft Visual C++ (MSVC) | Native Windows compilation |
| Windows API | Console setup and ANSI output |
| C runtime | Heap allocation, formatted output and random tiles |
| Visual Studio Code | Development and debugging |

## Project Structure

```text
2048/
├── main.cpp          # Program entry point and game loop
├── game.cpp          # Board management, movement, scoring, and rendering
├── game.h            # Game data structure and public function declarations
├── getch_fun.cpp     # Platform-specific keyboard input
├── getch_fun.h       # Keyboard input function declarations
└── README.md         # Project documentation
```

## Software Architecture

```text
main.cpp
    │
    ├── Initialize board and console
    │
    ├── getch_fun.cpp
    │       └── Read keyboard input
    │
    └── game.cpp
            ├── Process player command
            ├── Move and merge tiles
            ├── Update score
            ├── Generate a new tile
            ├── Render board
            └── Check for remaining moves
```

The program runs a simple loop: read input, process it, draw the board. The board doesn't know anything about the keyboard, so you can call the movement functions directly without touching the terminal.

### Board Representation

The game state holds the board's dimensions, a pointer to the cells, and the score.

```cpp
struct game {
    int rows;
    int cols;
    cell* cells;
    int score;
};
```

Each cell stores an integer, with `-1` meaning empty. To find the cell at a given row and column:

```cpp
index = row * cols + col;
```

Keeping everything in one block means there's no need to allocate each row separately, and any cell can be reached in constant time. Since the dimensions are set at runtime, square and rectangular boards both work.

### Movement Algorithm

All four directions go through a single routine. It's told where to start, how far apart neighboring cells are, how many lines to process and how long they are, and how to get from one line to the next.

| Direction | Starting side | Stride between cells |
|---|---|---|
| Left | Left edge | `+1` |
| Right | Right edge | `-1` |
| Up | Top edge | `+cols` |
| Down | Bottom edge | `-cols` |

For each row or column, the routine:

1. Sets up a temporary vector to track merges.
2. Walks through the occupied cells, starting from the side the tiles are moving toward.
3. Slides each tile to the first available spot.
4. Compares it with the tile just ahead of it.
5. Merges the two if they match and the tile ahead hasn't already merged.
6. Updates the score and marks the merged spot.

At the end, it reports whether anything on the board changed.

For example, moving left on a row of four identical tiles gives you two merged tiles. They don't keep merging in the same turn:

```text
Before: [2, 2, 2, 2]
After:  [4, 4, -, -]

Score increase: 8
```

Because the logic is shared, there's less duplicated code, and movement is easier to maintain and test.

### Memory Management

The engine allocates and frees the board itself. Creating a board checks the requested dimensions, works out how much memory is needed, marks every cell as empty and resets the score.

When you start a new board, the new memory is allocated *before* the old board is freed. That way, if the allocation fails, your current game isn't destroyed. The memory is released when you quit or when the game ends.

`std::vector`, `std::fill_n`, `std::fill` and `std::find` handle merge tracking, initialization and searching.

### Tile Generation and Scoring

After every move that changes the board, a new tile appears in a random empty spot. Its value is chosen roughly like this:

| Tile value | Probability |
|---|---:|
| 2 | 90% |
| 4 | 10% |

Randomness comes from the C runtime's pseudo-random generator. Each merge adds the new tile's value to your score. A move that changes nothing doesn't spawn a tile.

### Win and Game-Over Logic

Hitting 2048 doesn't stop the game. You can keep merging until you run out of moves.

To check for that, the game looks for an empty cell or two matching neighbors, horizontally or vertically. If the board is full and there are no matching neighbors, it's game over.

### Algorithmic Complexity

Here `R` is the number of rows and `C` is the number of columns.

| Operation | Time complexity | Additional space |
|---|---|---|
| Direct cell access | O(1) | O(1) |
| Board initialization | O(R × C) | O(R × C) board storage |
| Horizontal move | O(R × C²) worst case | O(C) |
| Vertical move | O(C × R²) worst case | O(R) |
| Legal-move check | O(R × C) worst case | O(1) |
| Board rendering | O(R × C) | O(1) |

Moves are quadratic in the length of a line in the worst case, because the routine scans for each tile's destination. The merge-tracking vector is reused from one line to the next. Placing a random tile involves scanning the board and then picking random positions until one is empty, so it tends to take more tries as the board fills up.

## Build and Run on Windows

### Prerequisites

- Windows 10 or Windows 11
- Microsoft Visual Studio Build Tools with the C++ desktop development workload
- Visual Studio Code with the Microsoft C/C++ extension (recommended)

You don't need a game engine, graphics framework or any third-party C++ library.

### Compilation

Open the **x64 Native Tools Command Prompt for Visual Studio** and go to the project folder. If it's on your desktop:

```cmd
cd /d "%USERPROFILE%\Desktop\2048"
code .
```

Then, in the VS Code terminal, compile the three source files with MSVC:

```powershell
cl /EHsc /std:c++17 /utf-8 /D_CRT_SECURE_NO_WARNINGS /Fe:2048.exe main.cpp game.cpp getch_fun.cpp
```

Run the program:

```powershell
./2048
```

or:

```powershell
.\2048.exe
```

If `cl` isn't recognized, make sure you opened VS Code from the Native Tools Command Prompt so it picks up the compiler settings.

### Start a Game

Enter the number of rows and columns as two positive integers. For a standard board:

```text
2048: Enter dimensions (rows columns):4 4
```

### Controls

| Key | Action |
|---|---|
| `w` | Move tiles up |
| `a` | Move tiles left |
| `s` | Move tiles down |
| `d` | Move tiles right |
| `n` | Start a new game with new dimensions |
| `q` | Quit |

Use lowercase keys. There's no need to press Enter after a move.

### Example Gameplay

Here's what the output looks like (without the tile colors):

```text
score:8
╔════════════════════╗
║0004 0004  **   **  ║
║ **  0002  **   **  ║
║ **   **   **   **  ║
║ **   **   **   **  ║
╚════════════════════╝
```

## Verification and Testing

The C++ engine was previously checked on Linux against the supplied reference implementation. The testing covered:

- 12 original checks for allocation, initialization, movement and board resizing.
- 12,000 randomized movement comparisons across all four directions and a range of rectangular board sizes.
- Comparisons of the returned move status, board contents and total score.
- Legal-move comparisons and out-of-bounds cell access checks.

Everything passed once an edge case with an empty 1×1 board was fixed. Keep in mind that these results only apply to the game engine that was tested. The Linux reference object files and comparison harness aren't included in the Windows source-only package, and these past results don't mean a separate native Windows test run was done.

If you want to check things manually on Windows:

| Test | What should happen |
|---|---|
| Create a 4 × 4 board | The board starts with one tile |
| Create a rectangular board | Display and movement follow the new dimensions |
| Move in each direction | Tiles shift and merge that way |
| Try an invalid move | No new tile appears |
| Merge equal tiles | Score goes up by the new tile's value |
| Start a new game | Board and score reset |
| Quit | The game exits |
| Enter invalid dimensions | The input is rejected |

## Troubleshooting

- **`cl` is not recognized:** Open the project from the x64 Native Tools Command Prompt, not a standalone PowerShell window.
- **Conflicting `getch` or `getche` declarations:** Use the Windows-compatible wrapper names `read_key` and `read_key_echo` consistently in the header, implementation and main program. The underlying Windows functions are still `_getch` and `_getche`.
- **Executable not found:** Check that compilation succeeded, then run `.\2048.exe` from the project folder.
- **Colors or borders look wrong:** Use the VS Code integrated terminal or Windows Terminal, with UTF-8 and ANSI support.

## Potential Improvements

- Make each line move in linear time by keeping track of a write index.
- Replace manual memory management with RAII, using `std::vector` or smart pointers.
- Add seeded random numbers and a portable, standalone test suite.
- Add undo, saved high scores and saved games.
- Build a graphical interface on top of the same game engine.
- Set up continuous integration to build and test on Windows automatically.

## Attribution

This project is based on an existing educational 2048 programming exercise and its reference materials. I don't claim the original puzzle concept or the underlying course materials as my own. If you distribute any of the source code, please respect the original contributors' rights, any applicable licenses and the course's publication rules.
