# Asteroids

A classic 2D arcade Asteroids clone built in Python. Navigate your ship through space, shoot down asteroids, and try to survive as long as possible!

## 📂 Project Structure

The game is modularized into several key components[cite: 1]:

*   **`main.py`**: The main entry point containing the game loop and display initialization.
*   **`player.py`**: Contains the logic for the player's ship, including movement, rotation, and shooting mechanics.
*   **`asteroid.py`**: Defines the behavior, rendering, and splitting logic for individual asteroids.
*   **`asteroidfield.py`**: A manager class responsible for spawning and maintaining the field of asteroids on the screen.
*   **`shot.py`**: Manages the projectiles fired from the player's ship.
*   **`circleshape.py`**: A base class used for handling circular collision detection between entities.
*   **`constants.py`**: Centralized configuration file for game settings (e.g., screen dimensions, velocities, radii).
*   **`logger.py`**: Custom logging utilities for debugging and tracking game events.

## 🛠️ Prerequisites

*   **Python:** Version 3.13[cite: 1]
*   **Package Manager:** [uv](https://github.com/astral-sh/uv) (This project uses `pyproject.toml` and `uv.lock` for lightning-fast dependency management)[cite: 1].

## 🚀 Installation

1.  **Clone the repository:**
    ```bash
    git clone <your-repo-url>
    cd asteroids_game
    ```

2.  **Install dependencies and set up the virtual environment:**
    Using `uv`, you can sync the exact dependencies from the lockfile:
    ```bash
    uv sync
    ```

## 🎮 Running the Game

Once your dependencies are installed, you can launch the game using `uv run`:
```bash
uv run main.py
```

![Screenshot](assets/img.png)
