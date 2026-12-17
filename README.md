# Minesweeper (C++ / Qt)
 
A desktop remake of Minesweeper on the expert board (16 × 30, 99 mines), written in C++ with the Qt 5 Widgets framework. It was a solo assignment for CS 3307 (Object-Oriented Analysis and Design) at Western University in Winter 2024, and my first C++ and GUI project.
 
![A game win with the "You Win!" showing](screenshot.png)
 
## Features
 
- **Expert board:** 16 rows × 30 columns, 99 mines
- **Safe first click:** mines are placed after the first click, never on that tile
- **Flood fill:** clicking an empty tile recursively opens the connected empty area and its numbered border
- **Right-click flagging:** place or remove a flag on any unrevealed tile
- **Win / loss handling:** reveals all mines, with *Play Again* / *Retry* or *Exit*
 
## How it's built
 
| File | Purpose |
| --- | --- |
| `main.cpp` | Creates the `QApplication` and main window, and starts the event loop |
| `mainwindow.h/.cpp` | Game logic: grid setup, mine placement, adjacent-mine counts, flood fill, win/loss |
| `tiles.h/.cpp` | `Tiles` class: the state of one cell (mine, revealed, flagged, adjacent-mine count) |
| `mypushbutton.h/.cpp` | `QPushButton` subclass that emits a custom signal on right-click |
| `resources.qrc`, `minesweeper_icons/` | Number, flag and mine icons compiled into the binary |
 
Game state (`Tiles`) is kept separate from the UI (`MainWindow`). Left and right clicks are connected to the game logic with Qt signals and slots.
 
## Build and run
 
Tested with Qt 5.15 on Ubuntu.
 
```bash
sudo apt install qtbase5-dev qt5-qmake build-essential
git clone https://github.com/Jawlt/Minesweeper.git
cd Minesweeper
```
 
The `RESOURCES` line in `minesweeper.pro` uses an absolute path from my machine. Change it to:
 
```
RESOURCES += resources.qrc
```
 
Then build and run. Running `qmake` regenerates the Makefile for your system.
 
```bash
qmake minesweeper.pro
make
./Minesweeper
```
 
## How to play
 
- **Left-click** a tile to reveal it. A number shows how many of its 8 neighbours are mines.
- **Right-click** a tile to place or remove a flag.
- Reveal every tile that isn't a mine to win.
 
## What I'd improve
 
- Use `std::vector` instead of fixed arrays and `#define` constants, so the board size could be changed at runtime.
- Manage memory with `std::unique_ptr` or value objects. `resetGame()` currently allocates new tiles without freeing the old ones.
- Keep build output out of the repo with a proper `.gitignore`, and use relative paths in the `.pro` file.
 
## My Portfolio Site
 
Jwalant Patel, [jawlt.github.io](https://jawlt.github.io)
 
