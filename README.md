<div align="center">

# 🧱 cub3D

**A first-person 3D maze rendered with raycasting, written in C with MiniLibX.**

![Language](https://img.shields.io/badge/language-C-blue?style=flat-square&logo=c)
![School](https://img.shields.io/badge/school-1337%20%7C%2042-black?style=flat-square)
![Graphics](https://img.shields.io/badge/graphics-MiniLibX-purple?style=flat-square)
![Platform](https://img.shields.io/badge/platform-macOS-lightgrey?style=flat-square&logo=apple)

</div>

---

## 📖 About

cub3D builds a 3D view out of a 2D map, the way early first-person shooters did. For each column of the screen, the program casts a ray from the player, finds the first wall it hits, and draws a vertical strip of wall texture whose height depends on how far away the wall is.

The project covers:
- **Raycasting** and the trigonometry behind it
- Drawing pixel by pixel into an image buffer with MiniLibX
- Mapping textures onto walls according to which side of a cell was hit
- Parsing and validating a scene file strictly
- Handling keyboard events and collisions

---

## 🎮 Controls

| Key | Action |
|---|---|
| `W` / `S` | Move forward / backward |
| `A` / `D` | Strafe left / right |
| `←` / `→` | Turn left / right |
| `ESC` or the window's ❌ | Quit cleanly |

---

## ⚙️ Build and run

**Requirement:** macOS with MiniLibX (`-lmlx -framework OpenGL -framework AppKit`).

```bash
git clone https://github.com/Mohammed7964/cub3D.git
cd cub3D
make
./cub3D maps/bom.cub
```

| Rule | Action |
|---|---|
| `make` | Builds `cub3D` |
| `make clean` | Removes object files |
| `make fclean` | Removes object files and the binary |
| `make re` | Rebuilds from scratch |

---

## 🗺️ The `.cub` scene file

```
NO imgs/north_texture.xpm
SO imgs/south_texture.xpm
WE imgs/west_texture.xpm
EA imgs/east_texture.xpm

F 15, 25, 50
C 25, 40, 75

11111
10001
10S01
10001
11111
```

| Element | Meaning |
|---|---|
| `NO` `SO` `WE` `EA` | Path to the `.xpm` texture for the walls facing each direction |
| `F` / `C` | Floor / ceiling color as `R, G, B` (0 – 255) |
| `1` | Wall |
| `0` | Empty floor |
| `N` `S` `E` `W` | The player's starting position and the direction they face (exactly one) |

The program prints `Error` and a message, then exits, when:
- the file does not end in `.cub` or cannot be opened
- an element is missing, repeated or unknown, or a texture can't be loaded
- a color is not three numbers between 0 and 255
- the map is not **closed** by walls, contains an unknown character, or has no player or more than one

---

## 🧩 How it works

```
  every frame (mlx_loop_hook)
        │
        ▼
  for x = 0 … WIDTH-1                          FOV = 60°
        │   ray angle = player angle − FOV/2 + x · FOV/WIDTH
        ▼
  ┌──────────────────────────────┐
  │ h_check: step along the      │
  │   horizontal grid lines      │──┐
  │ v_check: step along the      │  ├─► keep the closer hit
  │   vertical grid lines        │──┘      │
  └──────────────────────────────┘         ▼
                                   distance × cos(ray − player angle)
                                   (removes the fish-eye effect)
                                           │
                                           ▼
                           wall height = T_SIZE × distance to screen / distance
                                           │
                                           ▼
                     draw ceiling ▸ textured wall strip ▸ floor
```

- **Two intersection checks.** The ray is followed across horizontal grid lines and vertical grid lines separately. The closer hit is the wall, and whether it was vertical or horizontal, together with the ray's direction, decides which of the 4 textures to use.
- **Texture mapping.** The exact point where the ray hit the wall gives the texture's x column. The texture's y row is scaled to the wall strip's height.
- **Movement.** Keys set flags on press and clear them on release, so movement stays smooth while a key is held down. Before each step, a collision check keeps a buffer between the player and the walls.

| Folder / file | Role |
|---|---|
| `parsing/` | Reads and validates the `.cub` file: textures, colors, and the map |
| `ray_casting/` | Horizontal and vertical intersections, distances, textures, drawing |
| `init_mlx.c` · `init2_mlx.c` · `init3_mlx.c` | Window, images, hooks, movement and rotation |
| `get_next_line/` · `utils/` | Reading lines and string helpers |
| `errors/` | Error messages |
| `maps/` · `imgs/` | Example map and `.xpm` textures |

---

## 👥 Team

| | Login | GitHub |
|---|---|---|
| 🧑‍💻 | [**mel-badd**](https://profile.intra.42.fr/users/mel-badd) | [@Mohammed7964](https://github.com/Mohammed7964) |
| 🧑‍💻 | [**omaezzem**](https://profile.intra.42.fr/users/omaezzem) | [@omaezzem](https://github.com/omaezzem) |

---

<div align="center">

Made at **1337 Khouribga** 🇲🇦

</div>
