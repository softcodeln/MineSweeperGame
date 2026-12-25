# Minesweeper Game

A desktop **Minesweeper** game written in **Python** with **Tkinter**. Open every safe cell without hitting a mine.

---

## 🎮 How to Play

| Action | Effect |
|--------|--------|
| **Left-click** a cell | Opens it. The cell shows how many of its 8 neighbours are mines. If none are, the neighbouring cells open too. |
| **Right-click** a cell | Marks it as a suspected mine (orange). Right-click again to remove the mark. |
| Click a **mine** | The cell turns red and the game is over: **"You Lost"** |
| Open every safe cell | **"You Won!!"** |

A counter in the left panel shows how many cells are still closed.

---

## ⚙️ Settings

Change the game in [`settings.py`](settings.py):

```python
WIDTH = 1440                  # window width (px)
HEIGHT = 720                  # window height (px)
GRID_SIZE = 6                 # 6 × 6 board
CELL_COUNT = GRID_SIZE ** 2   # 36 cells
MINES_COUNT = CELL_COUNT // 4 # 9 mines (25% of the cells)
```

Increase `GRID_SIZE` for a bigger and harder board. The number of mines grows with it.

---

## 📂 Project Structure

```
MineSweeperGame/
├── main.py       # Builds the window (top, left and centre frames), creates the grid and starts the game loop
├── cell.py       # Cell class: buttons, clicks, counting neighbouring mines, random mine placement, win/lose checks
├── settings.py   # Window size, grid size and mine count
└── utils.py      # height_prct() / width_prct(): layout sizes as a percentage of the window
```

### How it works
- Every `Cell` is added to a class-level list, `Cell.all`.
- `Cell.randomize_mines()` picks `MINES_COUNT` cells at random with `random.sample`.
- `surrounded_cells` finds up to 8 neighbours, and `surrounded_cells_is_mine_length` counts the mines among them.
- When `Cell.cell_count` (closed cells) equals `MINES_COUNT`, every safe cell is open and the player wins.

---

## 🚀 Running

**Prerequisites:** Python 3. Tkinter is included with most Python installs. On Debian or Ubuntu, install it with `sudo apt install python3-tk`.

```bash
git clone https://github.com/softcodeln/MineSweeperGame.git
cd MineSweeperGame
python3 main.py
```

---

## 💡 Ideas for Improvement

- A flag counter and a timer
- Make the first click always safe
- Open empty areas recursively, as in classic Minesweeper
- A restart button instead of closing the game
- Difficulty levels (Easy / Medium / Hard)
