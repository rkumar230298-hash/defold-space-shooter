# Defold Space Shooter

A top-down 2D space shooter built with the [Defold](https://defold.com) game engine and Lua scripting. Dodge incoming enemy ships, shoot them down, and rack up points.

## Features

- Player ship with smooth left/right movement
- Continuous bullet firing with cooldown
- Enemy wave spawner — waves get progressively faster
- Score counter updated in real time
- Collision detection via Defold physics groups

## Controls

| Key | Action |
|-----|--------|
| ← / → | Move ship |
| Space | Fire bullet |

## Project Structure

```
defold-space-shooter/
├── game.project          # Defold project config
├── input/
│   └── game.input_bindings
└── main/
    ├── player.script     # Player movement + shooting + score tracking
    ├── bullet.script     # Bullet physics and off-screen cleanup
    ├── enemy.script      # Enemy movement and collision response
    └── spawner.script    # Wave spawner with increasing difficulty
```

## Getting Started

### Prerequisites

1. Download the [Defold editor](https://defold.com/download/) (free, cross-platform)
2. Java 11+ is required (bundled with the editor installer)

### Run the game

1. Open Defold editor
2. **File → Open Project** → select the `defold-space-shooter/` folder
3. Press **Project → Build** (or `Cmd/Ctrl+B`)
4. The game window opens automatically

### Notes

- Sprites / collections are referenced in scripts; create placeholder sprites in the editor for `player`, `enemy`, and `bullet` game objects and wire them to the scripts
- Physics collision groups should be: `player`, `enemy`, `bullet`
- Score label expects a game object named `score_label` with a label component

## Tech Stack

- **Engine**: Defold 1.x
- **Language**: Lua 5.1
- **Physics**: Defold 2D built-in physics
