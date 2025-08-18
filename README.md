# 🚦 Street Dash (OpenGL Game)

A simple **2D Frogger-style crossing game** built using **C++ and OpenGL (GLUT)**.  
The player controls a **robot** that must safely cross busy streets filled with moving cars.  

---

## 🎮 Game Description
- The player controls a **robot** that starts at the **bottom of the screen**.  
- Multiple cars move left and right across lanes.  
- The objective is to **reach the top of the screen** without colliding with any cars.  
- If the robot collides with a car → **Game Over**.  
- If the robot reaches the top → **You Win!**.  

---

## 🕹️ Controls
| Key              | Action                    |
|------------------|---------------------------|
| ⬆️ UP Arrow       | Move Forward (Up)         |
| ⬇️ DOWN Arrow     | Move Backward (Down)      |
| ⬅️ LEFT Arrow     | Move Left                 |
| ➡️ RIGHT Arrow    | Move Right                |
| SPACEBAR         | Navigate Screens (Home → Instructions → Game) |

---

## 📸 Screens
1. **Home Screen** – Title, authors, and start instruction.  
2. **Instructions Screen** – Explains the controls.  
3. **Gameplay Screen** – Robot vs. cars on the street.  
4. **Game Over Screen** – Shown on collision.  
5. **You Win Screen** – Shown when robot reaches the top safely.  

---
sudo apt-get update
sudo apt-get install freeglut3-dev build-essential
