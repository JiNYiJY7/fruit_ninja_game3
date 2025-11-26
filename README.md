# Fruit-Ninja-Game
A browser-based, hand-tracking Fruit Ninja game using MediaPipe. Control a glowing energy blade with your fingertip to slice fruits, trigger combos, avoid bombs, and enjoy directional juicy FX. Fast, responsive, and fully playable with webcam—no install required.

# 🍉 Fruit Ninja Game (Webcam Hand-Tracking)

A browser-based **Fruit Ninja–style game** where you use your **index finger as a glowing energy blade** to slice fruits in mid-air.  
Built with **MediaPipe Hand Landmarker + HTML Canvas**, featuring **directional juicy splashes**, pulp chunks, wall stains, combo texts, bombs, and Frenzy mode.

---

## 🎮 Gameplay

- 🖐 **Control**: Move your **index finger** in front of the webcam – the blade follows your hand in real time.
- 🍎 **Slice Fruits**:  
  +10 points per fruit, with satisfying **juicy spray, pulp, and organic splats**.
- 💣 **Avoid Bombs**:  
  Slicing a bomb costs **-30 points & -1 life**.
- ⭐ **Frenzy Power-Up**:  
  Slice ⭐ to trigger **Frenzy Mode** (faster, denser fruit rain).
- ❤️ **Lives & Timer**:  
  3 lives · 60 seconds per round.
- 🏆 **Best Score**:  
  Highest score is saved using `localStorage`.

---

## 🛠 Tech Stack

- **JavaScript (ES Modules)**
- **HTML5 Canvas 2D**
- **MediaPipe Tasks Vision – Hand Landmarker**
- Pure **CSS UI** (HUD, countdown, damage flash, overlays)

---

## ⚙️ How to Run

1. Clone the repo:
   ```bash
   git clone <your-repo-url>


Open index.html in a modern browser (Chrome/Edge recommended).
Allow camera permission.
Press Start Game, wait for 3–2–1 countdown, then start slicing. 🔪🍉

