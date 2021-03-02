# TrajectoryLab

TrajectoryLab is a mobile-focused physics puzzle prototype built in Unity.  
The player launches projectiles using touch input to solve physics-based challenges involving obstacles, targets, and environmental interactions.

This project was originally started as a learning exercise and has been refactored and expanded to demonstrate **production-style structure, clean architecture, and extensible gameplay systems** suitable for a professional portfolio.

---

## 🎯 Project Goals

- Demonstrate clean Unity project architecture
- Showcase mobile-friendly input handling
- Implement physics-based gameplay with trajectory prediction
- Create a scalable foundation for a puzzle game
- Serve as a portfolio-quality example of real-world Unity development

---

## 🕹️ Gameplay Overview

- Aim and launch projectiles using touch/mouse input
- Trajectory preview shows predicted path before firing
- Interact with:
  - Obstacles
  - Bounce surfaces
  - Targets
- Limited shots per level
- Reset and retry functionality

---

## 🧱 Architecture Overview

The project follows a separation-of-concerns approach:

- **Core** — Game lifecycle, level management, global state
- **Input** — Touch / mouse abstraction
- **Gameplay** — Projectile logic, launch mechanics, physics interactions
- **UI** — Power sliders, buttons, shot counter, feedback

See `Docs/Architecture.md` for details.

---

## 🛠️ Tech Stack

- Unity (2022+)
- C#
- Built-in Unity Physics
- Mobile-first input design

---

## 📁 Project Structure
```TrajectoryLab/  
├── Docs/  
├── UnityProject/  
│ ├── Assets/  
│ │ ├── Scripts/  
│ │ │ ├── Core/  
│ │ │ ├── Input/  
│ │ │ ├── Gameplay/  
│ │ │ └── UI/  
│ │ ├── Prefabs/  
│ │ ├── Scenes/  
│ │ └── Art/  
└── Builds/
```

---

## 🚀 Future Improvements

- More level mechanics
- Level selection screen
- Save system
- Simple progression system
- Performance optimizations for mobile

See `Docs/Roadmap.md`.

---

## 📸 Screenshots / GIFs

(Place in Docs/Screenshots)

---

## 🧑‍💻 Why This Project Exists

This project demonstrates how a simple prototype can be structured like a real product:
- Clean code
- Scalable architecture
- Clear separation of responsibilities
- Production-minded decisions

---
