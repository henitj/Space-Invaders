## README.md

# Space-Invaders (JS)

A faithful tribute to the 1978 arcade classic. This project implements a fully functional 2D space shooter environment, focusing on swarm movement patterns, player-defensive barriers, and escalating difficulty levels.

URL - https://space-invaders-six-zeta.vercel.app/

## 🚀 Features
* **Swarm Intelligence:** Alien invaders move in a synchronized "march" pattern, reversing direction and descending whenever a boundary is hit.
* **Projectile System:** Independent tracking for player and enemy missiles with distinct velocity vectors.
* **Destructible Cover:** Implementation of defensive shields that degrade pixel-by-pixel or in segments upon impact.
* **Collision Engine:** Bounding-box detection for ship, invaders, and barriers.
* **Game State Management:** Handles "Game Over," "Victory," and "Level Up" transitions with score persistence.

## 🛠️ Technical Stack
* **JavaScript (ES6):** Object-oriented programming for game entities (Player, Invader, Bullet).
* **HTML5 Canvas:** Dynamic sprite rendering and screen clearing.
* **CSS3:** UI layout and arcade-style typography.

## 🕹️ How to Play
1. **Clone the repository:**
   ```bash
   git clone https://github.com/HenitJain/Space-Invaders.git
   ```
2. **Launch:**
   * Open `index.html` in your browser.
3. **Controls:**
   * **Left/Right Arrows:** Move the tank.
   * **Spacebar:** Fire missiles.
   * **Goal:** Eliminate all aliens before they reach the bottom of the screen.

## 📂 Project Structure
* `index.html`: Entry point and canvas element.
* `entities.js`: Classes for the Player, Invader, and projectiles.
* `game.js`: The main loop handling updates and rendering.
* `README.md`: Documentation.

## ⚙️ Key Logic: The "March" Algorithm
The alien swarm is managed as a single group. To simulate the classic movement, the engine calculates the extreme left and right positions of the active invaders in every frame:

$$Edge_{Right} = \max(Invader.x + Invader.width)$$
$$Edge_{Left} = \min(Invader.x)$$

If $Edge_{Right} \ge Canvas.width$ or $Edge_{Left} \le 0$:
1. Reverse the horizontal velocity ($v_x = -v_x$).
2. Increment the vertical position ($y = y + \Delta y$) for the entire swarm.
3. Increase the move speed to ramp up difficulty as the invaders get closer.
