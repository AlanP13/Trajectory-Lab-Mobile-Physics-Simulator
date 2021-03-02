# Architecture Overview

This project is structured to resemble a small production Unity game rather than a tutorial prototype.

---

## 🧱 Design Principles

- Separation of concerns
- Low coupling between systems
- Testable and replaceable components
- Mobile-first design
- Data-driven where possible

---

## 📦 Folder Responsibilities

### Core
- GameManager
- LevelManager
- Bootstrap / scene flow
- Global state

### Input
- TouchInputProvider
- MouseInputProvider (for editor)
- Unified input interface

### Gameplay
- ProjectileController
- LaunchController
- TrajectoryPredictor
- Target and obstacle logic

### UI
- Power slider
- Shot counter
- Reset button
- Win / fail screens

---

## 🔁 Example Flow

1. Input system reads touch/mouse drag
2. Trajectory system predicts path
3. Launch system applies force
4. Projectile reports collision / success
5. Level system checks win/lose conditions

---

## 🧠 Why This Matters

This structure:
- Makes features easier to add
- Prevents spaghetti logic
- Mirrors real-world Unity production patterns
- Keeps systems testable and maintainable
