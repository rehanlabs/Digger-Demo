A **first-person 3D mining prototype** built in Unity for a private client.  
This project explores procedural terrain destruction, resource systems, and a loop of mining → selling → upgrading, implemented entirely from scratch.

---

## ⚙️ Technical Overview

- **Engine:** Unity (C#)  
- **Perspective:** First-Person (custom controller)  
- **Terrain System:**  
  - Procedurally segmented, destructible terrain with chunk-based management.  
  - Runtime mesh updates and collider regeneration for mined areas.  
- **Mining Mechanic:**  
  - Raycast-based detection and targeted terrain deformation.  
  - Real-time visual and audio feedback (particles, hit effects).  
- **Resource & Economy:**  
  - ScriptableObject-driven resource definitions (value, rarity, type).  
  - Core gameplay loop: collect → sell → upgrade.  
- **Inventory & Upgrades:**  
  - Weight-limited inventory with stackable resources.  
  - Drill and capacity upgrades loaded from data configs.  
- **Persistence:**  
  - JSON-based save/load system for progression.  
- **UI:**  
  - Minimal HUD for stats (depth, capacity, drill power).  
  - Shop and upgrade menus via Unity UI Toolkit.  

---

## 🧠 Key Learnings

- Implemented **procedural mesh modification** and runtime collider updates.  
- Learned **data-driven gameplay architecture** with ScriptableObjects.  
- Managed **runtime performance** for dynamically updating environments.  
- Built a complete **mining–economy loop** with progression and upgrades.  
- Structured systems with **modular, reusable components**.  

---

## 🏆 Achievements

- First end-to-end **FPP mining gameplay prototype** developed independently.  
- Created **terrain destruction and resource generation** without third-party assets.  
- Delivered a **stable, optimized APK** for mobile testing and client review.  

---

## 📦 Project Info

- **Platform:** Android  
- **Engine:** Unity  
- **Role:** Solo Developer  
- **Client:** Private  
- **Status:** Prototype  

---
