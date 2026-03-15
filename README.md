# Slot Car Racing

A 3D slot car racing game written entirely in **x86 Assembly (FASM)** using **OpenGL 4.3** and **Win32 API**.

![Main Menu](img/image.png)

## Features

- Written entirely in x86 assembly (~7400 lines of code)
- 3D graphics powered by OpenGL 4.3 with GLSL 430 shaders
- Car physics: acceleration, friction, speed limiting on curves, free fall
- Track built on Catmull-Rom splines
- Shadow mapping
- Phong lighting model
- OBJ format 3D model loading
- Audio support (background music, menu sounds)

## Screenshots

### Gameplay
![Gameplay](img/Screenshot%202026-03-16%20022124.png)

### Controls
![Controls](img/Screenshot%202026-03-16%20022143.png)

## Game Modes

- **2 Players** — local two-player race
- **Bot Race** — race against a bot
- **Time Trial** — solo time attack

## Controls

| Key | Action |
|-----|--------|
| `A` | Accelerate (drive forward) |
| `R` | Respawn (return to track) |
| `ESC` | Return to menu |

## Building

### Requirements

- [FASM](https://flatassembler.net/) (Flat Assembler)
- Windows

### Compilation

```bash
fasm src/Main.asm bin/game.exe
```

### Running

```bash
bin/game.exe
```

A precompiled `game.exe` is already available in the `bin/` folder.

## Project Structure

```
├── src/            # Source code (ASM)
│   ├── Main.ASM        # Entry point, window management
│   ├── Init.ASM        # OpenGL, shader, and texture initialization
│   ├── Drawing.ASM     # Scene rendering, shadows, HUD
│   ├── Physics.ASM     # Car physics simulation
│   ├── Spline.ASM      # Catmull-Rom splines for track
│   ├── Matrix.ASM      # 4x4 matrix operations
│   ├── Vector.ASM      # Vector operations
│   ├── Quaternion.ASM   # Quaternion rotations
│   ├── Mesh.ASM        # 3D mesh handling
│   ├── OBJ.ASM         # OBJ file parser
│   ├── UI.ASM          # User interface and menus
│   └── ...
├── shaders/        # GLSL shaders
├── models/         # 3D models (OBJ)
├── textures/       # Textures (BMP)
├── audio/          # Audio files
├── img/            # Screenshots
├── docs/           # Documentation
├── include/        # FASM header files
└── bin/            # Compiled binaries
```

## Dependencies

- `OPENGL32.DLL` — graphics
- `libzplay.dll` — audio playback (bundled in `bin/`)
- `WINMM.DLL` — Windows multimedia
- Standard Windows libraries (KERNEL32, USER32, GDI32)

## Tech Stack

- **Language:** x86 Assembly (FASM)
- **Graphics:** OpenGL 4.3 Core Profile
- **Shaders:** GLSL 430
- **Platform:** Windows (Win32 API)
