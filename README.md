# Conway's Game of Life

An implementation of [Conway's Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life) in C, using OpenGL and GLFW for graphics.

The simulation runs on the GPU: a compute shader updates every cell each generation.

## Features

- 128 x 128 grid
- Edges wrap around, so patterns leaving one side reappear on the other
- Draw your own starting pattern with a keyboard-controlled cursor
- About 10 generations per second

## The Rules

- A live cell with two or three live neighbors survives
- A dead cell with exactly three live neighbors becomes alive
- Every other cell is dead in the next generation

## Controls

| Key | Action |
| --- | --- |
| `Space` | Pause / resume (the game starts paused) |
| `W` `A` `S` `D` | Move the cursor |
| `Enter` | Toggle the selected cell (while paused) |
| `R` | Clear the board (while paused) |

## Building

### Requirements

- Windows
- A GPU and driver that support OpenGL 4.3 or later
- GCC, Make and GLFW, for example through [MSYS2](https://www.msys2.org/)

In an MSYS2 UCRT64 terminal, install the tools:

```bash
pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-glfw make
```

Then build and run from the project folder:

```bash
make
./game.exe
```

Run the game from the project folder, because it loads the `.glsl` shader files from the current directory.

## How It Works

The board is stored in two GPU buffers. Each generation, the compute shader reads the current state from one and writes the next state to the other, then the two swap roles. Cells are drawn with instanced rendering, directly from the current buffer.

## Download

[**Download for Windows**](https://github.com/Tyler-Williams123/Conways-Game-of-Life/releases/latest/download/Conways-Game-of-Life.zip). Extract the whole zip, then run `game.exe`.
