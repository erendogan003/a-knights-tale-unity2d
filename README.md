# A Knight's Tale — Educational 2D Physics Platformer (Unity & C#)

[![Play Live in Browser](https://img.shields.io/badge/Play_Live-WebGL_Browser_Build-16a34a?style=for-the-badge)](https://erendogan003.github.io/a-knights-tale-unity2d/)
[![Unity](https://img.shields.io/badge/Engine-Unity_2D-111827?style=for-the-badge&logo=unity)](https://unity.com)
[![C#](https://img.shields.io/badge/Language-C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)]()

<p align="center">
  <img src="icon.png" alt="A Knight's Tale Icon" width="180" />
</p>

**A Knight's Tale** is an educational 2D physics-based platformer developed in **Unity (2D Core)** and **C#** during an **Erasmus+ exchange semester at the Polytechnic Institute of Castelo Branco (IPCB), Portugal**.

The game combines classic 2D platforming physics with environmental sustainability education, challenging players to navigate obstacles and collect/sort recyclable materials through responsive `Rigidbody2D` interactions.

---

## Play Instantly in Browser (WebGL)

No installation required — play the compiled WebAssembly (`WebGL`) build directly in your browser:  
👉 **[Launch A Knight's Tale (WebGL)](https://erendogan003.github.io/a-knights-tale-unity2d/)**

---

## Engineering & Gameplay Mechanics

- **2D Physics Character Controller (`C#` / `Rigidbody2D`):** Smooth horizontal movement, jump impulse control, and ground-check collision handling.
- **Trigger & Collision Collection Pipeline:** Object-tagged recyclable items with real-time collision feedback, score aggregation, and educational loop states.
- **Cross-Platform WebAssembly Export (`WebGL`):** Compiled into clean HTML5 Canvas + `.wasm` assets for zero-install browser execution.
