# Defold Space Shooter

A top-down 2D space shooter built with the [Defold](https://defold.com) game engine and Lua scripting. Dodge incoming enemy ships, shoot them down, and rack up points.

## Features

- Player ship with smooth left/right movement
- Continuous bullet firing with cooldown
- Enemy wave spawner — waves get progressively faster
- Score counter updated in real time
- Collision detection via Defold physics groups (player / enemy / bullet)

## Controls

| Key | Action |
|-----|--------|
| ← / → | Move ship |
| Space | Fire bullet |

## Project Structure

```
defold-space-shooter/
├── game.project                  # Defold project config
├── input/
│   └── game.input_bindings       # Key bindings (move_left, move_right, shoot)
├── assets/
│   ├── sprites.atlas             # Sprite atlas wiring player/enemy/bullet PNGs
│   ├── player.png                # Player ship sprite (8×8 placeholder)
│   ├── enemy.png                 # Enemy ship sprite (8×8 placeholder)
│   ├── bullet.png                # Bullet sprite (8×8 placeholder)
│   └── fonts/
│       └── score.font            # Font used by the score label
└── main/
    ├── main.collection           # Bootstrap collection (player, spawner, HUD)
    ├── player.script             # Player movement + shooting + score update
    ├── bullet.script             # Bullet velocity and off-screen cleanup
    ├── enemy.script              # Enemy movement and collision response
    ├── spawner.script            # Wave spawner with increasing difficulty
    ├── bullet.go                 # Bullet game object (sprite + script + collision)
    ├── bullet.collisionobject    # Bullet collision shape (group: bullet / mask: enemy)
    ├── enemy.go                  # Enemy game object (sprite + script + collision)
    └── enemy.collisionobject     # Enemy collision shape (group: enemy / mask: bullet)
```

## Getting Started

### Prerequisites

1. Download the [Defold editor](https://defold.com/download/) (free, cross-platform)
2. Java 11+ is required (bundled with the editor installer)

### Run the game

1. Open the Defold editor
2. **File → Open Project** → select the `defold-space-shooter/` folder
3. Press **Project → Build** (`Cmd/Ctrl+B`)
4. The game window opens automatically

The project is self-contained: all sprites, fonts, collision objects, and the bootstrap collection are included. Replace the placeholder PNGs in `assets/` with your own artwork at any time.

## Tech Stack

- **Engine**: Defold 1.x
- **Language**: Lua 5.1
- **Physics**: Defold 2D built-in physics (COLLISION_OBJECT_TYPE_KINEMATIC)
