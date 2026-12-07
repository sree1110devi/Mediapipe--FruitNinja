# Mediapipe Fruit Ninja

A webcam-controlled Fruit Ninja-style arcade game built with Python, Pygame, OpenCV, and MediaPipe Hands. Track your index fingertip in real time to slice flying fruits, build combos, and avoid bombs.

## Features

- **Real-time hand tracking:** Uses MediaPipe Hands (`max_num_hands=1`) via your webcam to track your index fingertip (landmark 8) with smoothed blade movement and a fading blade trail.
- **6 fruit types:** Apple, orange, lemon, watermelon, plum, and strawberry with splash particle effects.
- **Bombs & Game Over:** Slicing a bomb triggers an explosion and ends the game immediately.
- **Score & Combo tracking:** Earn points for each sliced fruit and build combos until a fruit falls off-screen.

## Requirements

- Python 3.8+
- A working webcam
- Python packages:
  - `pygame`
  - `opencv-python`
  - `mediapipe`

## Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/sree1110devi/Mediapipe--FruitNinja.git
   cd Mediapipe--FruitNinja
   ```

2. (Optional) Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install pygame opencv-python mediapipe
   ```

4. Start the game:
   ```bash
   python slice.py
   ```

## Controls

- **Index fingertip:** Move your hand in front of the webcam to control the blade and slice fruits.
- **`R`:** Restart after Game Over.
- **`Esc`:** Quit the game.
