# Kintsugi

**I broke it on purpose. Watch gold heal it.**

A hand-painted porcelain vase falls and shatters into 58 pieces. Molten gold spreads between them, every piece flies home on its own path, and the vase stands again with its cracks turned into golden lines.

Kintsugi is the Japanese art of repairing broken pottery with lacquer and gold, so that the repair becomes part of its beauty.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- A real fracture: the vase is cut into 58 solid pieces with thick edges that fit together exactly
- Rigid body physics for the break: gravity, spin, bounce and friction for every piece, shown in slow motion
- Molten gold that spreads, cools and turns into raised, polished seams
- Porcelain with sharp studio reflections, soft shadows and a mirror floor
- Blue and white decoration painted entirely by code: peonies, buds, vines, waves and lotus panels
- Wind time forwards and backwards by hand

## Technologies

Python, NumPy, SciPy, Numba, ModernGL (OpenGL 3.3, GLSL) and pygame-ce. The painting was made with Cairo.

## Dependencies

Python 3.10 or newer, a graphics card that supports OpenGL 3.3, and the packages in `requirements.txt`.

## Installation

Unzip `Kintsugi.zip`, open a terminal in the `Kintsugi` folder and run:

```bash
pip install -r requirements.txt
```

## Run it

```bash
python main.py
```

The window opens black for a while the first time, because the program cuts the vase and simulates the break before it starts.

| Option | What it does |
|---|---|
| `--size 1080 1112` | Window or picture size. A smaller size runs faster |
| `--frames out` | Save all 570 frames to the folder `out` |
| `--frames out --only 0 100 400` | Save only these frames |

The window has no sound: the music in the reel was made separately.

## Controls

| Control | What it does |
|---|---|
| `B` | Break the vase again |
| `H` | Jump to the healing |
| `←` `→` | Hold to wind time back and forward |
| `Space` | Pause |
| Drag | Orbit the camera |
| Scroll | Zoom |
| `S` | Save a picture |
| `Esc` | Quit |

## Project structure

```
Kintsugi/
├── main.py            window, camera and controls
├── shape.py           the outline of the vase
├── paint.py           paints porcelain.png (optional)
├── porcelain.png      the finished painting
├── shards.py          cuts the vase into pieces
├── story.py           fall, break and healing
├── studio.py          light, porcelain and gold
├── requirements.txt
└── README.md
```

## How it works

1. `shards.py` picks 58 points on the vase. Every spot belongs to its nearest point, and space is bent a little so that the borders look like cracks. The pieces are cut along those borders and given thick edges.
2. `story.py` simulates the break. Each piece bounces and slides on the floor by itself. Pieces do not collide with each other, so on the floor some of them overlap.
3. For the healing, every piece travels from where it landed back to its own place in the vase. This part is choreography, not physics.
4. `studio.py` knows how far every point is from the nearest crack. Close to a crack it draws gold instead of porcelain.

## Make it yours

- Number of pieces: `PIECES` in `shards.py`
- A different break: the `seed` in `shatter` and in `Story`
- Shape of the vase: the tables `_Y` and `_R` in `shape.py`, then run `paint.py` again (`pip install cairocffi opencv-python`)
- Width of the gold seams: `wide` in the porcelain shader in `studio.py`
