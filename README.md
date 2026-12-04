# Pong Game

A two-player Pong game built in Python using the built-in `turtle` module.

## Controls

- **Left Paddle:** `W` (up) and `S` (down)
- **Right Paddle:** `Up Arrow` (up) and `Down Arrow` (down)

## How It Works

- **Ball movement & speed:** The ball bounces off the top and bottom walls and speeds up slightly each time it hits a paddle.
- **Scoring:** Missing the ball awards a point to the opponent and resets the ball to the center with its starting speed.
- **Project structure:**
  - `main.py` — Sets up the screen, keyboard bindings, game loop, collision checks, and scoring.
  - `paddle.py` — Defines the `Paddle` class and vertical movement.
  - `ball.py` — Handles ball movement, wall/paddle bounces, speed scaling, and resets.
  - `scoreboard.py` — Tracks and renders scores for both players.

## Running the Game

```bash
python main.py