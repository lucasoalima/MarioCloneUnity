<h1 align="center">Mario Clone — Unity 2D Platformer</h1>

<p align="center">
  A 2D platformer inspired by classic Super Mario, built in <b>Unity</b> with <b>C#</b>.
  A personal project to practice game development: player physics, enemy AI, collectibles
  and level/camera logic.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Unity-2021.3.18f1-black?logo=unity" alt="Unity">
  <img src="https://img.shields.io/badge/Language-C%23-239120?logo=csharp" alt="C#">
</p>

---

## 🎮 Gameplay

> _Add a short gameplay GIF/screenshot here (e.g. `images/gameplay.gif`) — record it from the
> Unity Play mode. Unity projects can't be rendered outside the editor, so this needs a manual capture._

<!-- ![Gameplay](images/gameplay.gif) -->

**Controls:** `←` / `→` to move, `Space` to jump.

---

## ✨ Features
- Side-scrolling player movement and jumping with physics (`Player.cs`).
- Enemy with basic patrol/collision AI; stomp-to-defeat (`EnemyAI.cs`).
- Interactive question blocks (`QuestionBlock.cs`).
- Smooth camera that follows the player (`CameraFollow.cs`).
- Level end / castle trigger (`Castle.cs`) and a Game Over scene.

---

## 🛠️ Built with
- **Unity 2021.3.18f1** (2D) · **C#**

---

## 🚀 How to run
1. Install **Unity Hub** and **Unity 2021.3.18f1** (same version avoids import issues).
2. In Unity Hub: **Add** → select this project folder.
3. Open it, then open **`Assets/Scenes/Level1.unity`**.
4. Press **Play** ▶.

---

## 📁 Project structure
```
MarioCloneUnity/
├── Assets/
│   ├── Scripts/     # Player, EnemyAI, QuestionBlock, CameraFollow, Castle (C#)
│   ├── Scenes/      # Level1, GameOver, SampleScene
│   └── Graphics/    # sprites (player, enemies, blocks, scenery)
├── Packages/        # Unity package manifest
└── ProjectSettings/ # Unity project settings
```

---

<h3 align="center">
  Lucas Soares de Lima
  <br/>
  <a href="https://www.linkedin.com/in/lucasoalima/">LinkedIn</a> &middot;
  <a href="https://github.com/lucasoalima">GitHub</a>
</h3>
