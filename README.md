# Dodger Game

A simple arcade-style game implemented in Jack as part of the Nand to Tetris course (Project 9, Reichman University).

The player controls a character that moves between three lanes to dodge falling obstacles. The goal is to survive as long as possible and achieve a high score before losing all lives.

## Demo

[Watch the gameplay video](https://drive.google.com/drive/folders/1-fS9RBPpU96CTteZ0vWgsbupbN3RxrHx?usp=sharing)

## Architecture

The game is built using object-oriented design, with each class responsible for a specific part of the game logic:

- **Main** — Entry point of the program. Controls the main game loop, handles keyboard input, manages timing, spawns obstacles, updates game state, and coordinates rendering and collision checks (including the start screen and game-over screen).
- **Player** — Represents the user-controlled character. Stores player position, handles movement between lanes, and renders a custom 16×16 bitmap.
- **Obstacle** — Represents a single falling obstacle. Each obstacle can be activated, moved downward at a fixed speed, drawn on screen, and deactivated when it leaves the screen or collides with the player.
- **ObstacleManager** — Manages a fixed pool of obstacles. Controls obstacle spawning (using a round-robin lane system), updates obstacle movement, and performs collision detection with the player.
- **HUD** — Displays the game's score and remaining lives. Updates the score during gameplay and shows a game-over message when the player loses all lives.

## Technical Highlights

- Object-oriented design with cleanly separated components
- Memory management and input handling in a constrained low-level environment
- Real-time game loop with collision detection
- Fixed object pool pattern for obstacle management
- Custom bitmap rendering

## How to Run

1. Open the project in the Nand to Tetris VM Emulator
2. Load the compiled `.vm` files
3. Run the program

## Source Files

All Jack source files are located in the [`dodger-game/`](./dodger-game) folder.

## Course Context

This project was developed as part of the Nand to Tetris course at Reichman University, demonstrating systems-level thinking and resource-aware engineering within the Jack/Hack platform.

## Team

- Romy Gersht
- Arielle Shinar
- Shira Malamud
