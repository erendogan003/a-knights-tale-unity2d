# A Knight's Tale — Educational 2D Physics Platformer (Unity & C#)

[![Play on Official IPCB Portal](https://img.shields.io/badge/Play_Live-Official_IPCB_Portal-111111?style=for-the-badge)](https://games.ipcb.pt/jogar.php?id=99)
[![Unity](https://img.shields.io/badge/Engine-Unity_2D-111827?style=for-the-badge&logo=unity)](https://unity.com)
[![C#](https://img.shields.io/badge/Language-C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)]()

<p align="center">
  <img src="icon.png" alt="A Knight's Tale Icon" width="180" />
</p>

**A Knight's Tale** is an educational 2D physics-based platformer developed in **Unity (2D Core)** and **C#** during an **Erasmus+ exchange semester at the Polytechnic Institute of Castelo Branco (IPCB), Portugal**, and officially published on IPCB's university game portal.

The game combines classic 2D platforming physics with environmental sustainability education, challenging players to navigate obstacles and collect/sort recyclable materials through responsive `Rigidbody2D` interactions.

---

## Play Instantly in Browser

Play directly on the **Polytechnic Institute of Castelo Branco** official portal:  
👉 **[Play A Knight's Tale on games.ipcb.pt](https://games.ipcb.pt/jogar.php?id=99)**

---

## Engineering & Gameplay Mechanics

- **2D Physics Character Controller (`C#` / `Rigidbody2D`):** Smooth horizontal movement, jump impulse control, and ground-check collision handling.
- **Trigger & Collision Collection Pipeline:** Object-tagged recyclable items with real-time collision feedback, score aggregation, and educational loop states.
- **Cross-Platform WebAssembly Export (`WebGL`):** Compiled into clean HTML5 Canvas + `.wasm` assets for zero-install browser execution.
