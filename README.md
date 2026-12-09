<div align="center">

# 🚢 Sea Battle

**Seven ships, one console, no menus.**

A complete Battleship duel in a single Python file: a 10×10 NumPy board, colorama-coloured turns, a GIF intro rasterised to ASCII, and a bot that fires at random. Type `row,col` to place your ships and to shoot.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-limitations)
[![Interface](https://img.shields.io/badge/Interface-Console-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)](#-how-to-play)
[![NumPy](https://img.shields.io/badge/NumPy-10%C3%9710%20board-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![colorama](https://img.shields.io/badge/colorama-ANSI%20colour-FFB000?style=for-the-badge&logo=python&logoColor=white)](https://pypi.org/project/colorama/)
[![License](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge&logo=gnu&logoColor=white)](LICENCE)

[Quick Start](#-quick-start) · [How to Play](#-how-to-play) · [Rules](#-rules) · [Limitations](#-limitations) · [License](#-license)

</div>

---

## 📑 Table of Contents

- [Quick Start](#-quick-start)
- [Features](#-features)
- [How to Play](#-how-to-play)
- [Project Structure](#-project-structure)
- [Requirements & Installation](#-requirements--installation)
- [Rules](#-rules)
- [Limitations](#-limitations)
- [License](#-license)

---

## ⚡ Quick Start

```bash
git clone https://github.com/4q4r/Sea_Battle.git
cd Sea_Battle
pip install numpy colorama "pillow<10"
python main.py
```

Run the script from the project directory: `main.py` opens [`start.gif`](start.gif) by relative path, so a different working directory stops the intro.

> **Pillow 9.x is required.** The intro calls `ImageFont.getsize`, which Pillow 9.2 deprecated and Pillow 10 removed. On Pillow 10 or newer the script stops with `AttributeError` before the first prompt — see [Limitations](#-limitations).

---

## ✨ Features

| Capability | Implemented in | What it does |
| :-- | :-- | :-- |
| One-file game | `main.py` | Intro, fleet placement, turn loop, and result check all live in a single ~11 KB script. |
| 10×10 board | `main.py` | Four NumPy `int` arrays — `user`, `bot`, `user_attack`, `bot_attack` — hold both fleets and both firing grids. |
| Seven-ship fleet | `main.py` | Each side gets 7 ships of one cell; placement rejects any cell that touches an existing ship. |
| Coloured console | `main.py` | colorama paints prompts green, the block banner red, and hit/miss lines cyan on a Windows console. |
| ASCII intro | `main.py`, `start.gif` | A 600×200 GIF is opened with Pillow, each frame is matched glyph-by-glyph to ASCII characters, and the animation is printed twice before setup. |
| Random bot | `main.py` | The opponent scatters its fleet with `random.randrange` and fires at a uniformly random cell each turn. |
| Dependency helper | `setup.py` | A plain script that shells out to `pip install numpy colorama pillow` — convenient, but not a setuptools manifest. |

---

## 🎮 How to Play

```mermaid
flowchart TD
    A["python main.py"] --> B["start.gif frames converted to ASCII<br/>animation printed twice"]
    B --> C["Place 7 ships<br/>type row,col"]
    C --> D["Bot scatters 7 ships<br/>random.randrange 0-9"]
    D --> E["Player fires<br/>type row,col"]
    E --> F{"Cell already fired at?"}
    F -- yes --> E
    F -- no --> G{"Ship on that cell?"}
    G -- hit --> H["Mark the cell and its 8 neighbours<br/>bot_ships -= 1"]
    G -- miss --> I["Mark the cell as fired"]
    H --> J["sleep 3 s, then the bot fires<br/>a random cell"]
    I --> J
    J --> K{"Both fleets empty?"}
    K -- no --> E
    K -- yes --> L["Print the result banner"]
```

1. Start the script and let the ASCII intro finish. It clears the console between frames with `cls`.
2. Place your seven ships one by one. The prompt asks for a cell in `row,col` form; `3,3` means row 3, column 3. Valid indices are `0`–`9`.
3. After each placement the board is reprinted with `1` on every ship.
4. On your turn, fire at one cell using the same `row,col` form. A hit prints `Убил!` and marks the impact plus its eight neighbours; a miss prints `Промах!`.
5. The bot answers after a short pause, announced as `Ход бота`.
6. The game ends when both fleet counters reach zero — read [Limitations](#-limitations) before you expect a single winner banner.

### On-screen messages

The interface is Russian; the table below is a translation aid, not a second interface.

| Printed text | Meaning | When it appears |
| :-- | :-- | :-- |
| `Введите место для установки корабля(Формат: 3,3)` | "Enter a cell to place a ship (format: 3,3)" | Once per ship during setup |
| `Введите точку для выстрела(Формат: 3,3)` | "Enter a cell to fire at (format: 3,3)" | Every player turn |
| `Убил!` | "Hit" | A shot lands on a ship |
| `Промах!` | "Miss" | A shot lands on water |
| `Ход бота` | "Bot's turn" | After each player shot |
| `Вы проиграли` / `Вы выиграли` | "You lost" / "You won" | After the turn loop exits |

---

## 📁 Project Structure

```text
Sea_Battle/
├── main.py      # whole game: ASCII intro, placement, turn loop, result check
├── setup.py     # pip wrapper that installs numpy, colorama, and pillow
├── start.gif    # 600×200 GIF intro, converted to ASCII at launch
├── README.md    # this file
└── LICENCE      # GNU GPL v3 text (spelled "LICENCE")
```

There are five tracked files and no test suite, CI configuration, `requirements.txt`, or `pyproject.toml`.

---

## 🧰 Requirements & Installation

| Requirement | Why it is needed |
| :-- | :-- |
| **Windows** | `main.py` calls `ctypes.windll.kernel32.SetConsoleTitleA` and clears the console with `os.system('cls')`; both are Win32-only. |
| **Python 3 with pip** | Runs the game and the bundled installer. |
| **NumPy** | Holds the four 10×10 integer grids and their indexing. |
| **colorama** | Provides the ANSI colour codes used for prompts and results. |
| **Pillow 9.x** | Extracts GIF frames and renders glyph masks for the ASCII intro. Pillow 10 removed `ImageFont.getsize`, which the intro still calls. |

### 1. Clone the repository

```bash
git clone https://github.com/4q4r/Sea_Battle.git
cd Sea_Battle
```

### 2. Install the dependencies

```bash
pip install numpy colorama "pillow<10"
```

`python setup.py` is the bundled alternative: it prints a banner and runs `pip install numpy colorama pillow` without version pins. Because an unpinned install resolves to Pillow 10 or newer on a current Python, the explicit command above is the reliable path. If pip cannot find a 9.x wheel for your interpreter, use an older Python that Pillow 9 supports.

### 3. Run the game

```bash
python main.py
```

The script opens `start.gif` relative to the current directory, so start it from the repository root.

---

## 📜 Rules

### Fleet

- Each side has **7 ships**, and every ship occupies **exactly one cell** — this is not the classic 1×4 / 2×3 / 3×2 / 4×1 fleet.
- Ships may not touch, not even diagonally. The placement check examines all eight surrounding cells.
- The player places ships manually; the bot scatters its seven ships with `random.randrange(0, 10)` and retries on a collision.

### Board legend

| Value | Grid | Meaning |
| :-- | :-- | :-- |
| `0` | any grid | Untouched cell |
| `1` | `user`, `bot` | Ship |
| `2` | `user_attack`, `bot_attack` | Fired-at cell — hits and misses are both stored as `2` |

### Shots

- One shot targets one cell, entered as `row,col`.
- Firing at a cell that is already `2` on your attack grid re-prompts instead of consuming the turn.
- A hit marks the target and all eight neighbours as `2`. Because ships cannot touch, those neighbours are always water, so a hit displays as a 3×3 block.
- The attack grid does not distinguish a hit from a miss; only the `Убил!` / `Промах!` line does.
- The bot fires uniformly at random and does not follow up on a hit — there is no hunt or target mode.
- Hits decrement `bot_ships` or `user_ships`; the loop runs until **both** counters are zero, then prints the result checks.

---

## ⚠️ Limitations

| Area | Reality |
| :-- | :-- |
| **Platform** | Windows only. On Linux or macOS the script stops at the console-title call with `AttributeError: module 'ctypes' has no attribute 'windll'`, after the intro has already run. |
| **Pillow version** | `convert_image_to_ascii` calls `ImageFont.getsize`, removed in Pillow 10. The game cannot pass the intro on Pillow 10+; pin `pillow<10`. |
| **Input validation** | Coordinates are split on `,` and cast with `int()`; there is no range check. `10` or higher raises an uncaught `IndexError`, and negative values silently use Python's wrap-around indexing. |
| **Silent placement loss** | When a chosen cell touches a ship, `inputs()` sets a local `pot = 0`, but the outer `if pot == 0` reads the loop-level `pot`, which never changes. The ship is skipped with no message and no retry, while `i` still advances — the fleet can end up smaller than 7 while `user_ships` stays 7. |
| **Bot on a repeat cell** | If the bot picks a cell it already fired at, the retry branch evaluates `if bot_attack != 2` on the whole 10×10 array. NumPy raises `ValueError: The truth value of an array with more than one element is ambiguous`. |
| **Two result banners** | The loop condition is `while user_ships != 0 or bot_ships != 0`, and the two result checks are independent `if`s. Play continues until both fleets are empty, and then both `Вы проиграли` and `Вы выиграли` can print. |
| **Packaging** | `setup.py` is a pip wrapper, not a setuptools manifest. There are no pinned requirements, tests, or CI. |

---

## 📄 License

GNU General Public License v3.0. The full text ships as [`LICENCE`](LICENCE) — the file uses the British spelling. GitHub detects it as `GPL-3.0`.

The game reports itself as `Sea Battle by httpshotmaker` in the console title; the original README links to the author at <https://ltx.bio/httpshotmaker>. No warranty is provided; see the license text for the terms.
