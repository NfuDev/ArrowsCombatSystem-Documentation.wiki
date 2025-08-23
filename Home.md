# Arrows Combat Plugin

**Arrows Combat**Revolutionize your Unreal Engine combat development. This highly optimized, plug-and-play plugin provides a complete and customizable combat system, ideal for rapid prototyping and full-scale production in hack-and-slash, adventure, and action games. Experience unparalleled flexibility and performance right out of the box.


---

## ✨ Features
- Attach **`UArrowsCombatComponent`** to any character to give it combat capabilities.
- Define attacks and executions via **DataTables** (`FAttackRow`, `FExecutionRow`).
- Supports **combos, input buffering, and reaction syncing**.
- Provides **Blueprint utility functions** through `UArrowsCombatBlueprintLibrary`.
- Includes a set of **custom AnimNotifyStates** for handling input dead zones, damage periods, reactions, and execution syncing.
- Integrated with **Unreal’s Motion Warping system** for smooth combat-driven root motion.

---

## 📦 Installation
1. Copy the `ArrowsCombat` plugin folder into your project’s `Plugins/` directory.
2. Enable **Arrows Combat** in the **Plugins** menu inside Unreal Editor.
3. Restart the editor.

---

## 🚀 Quick Start
1. Add a **`UArrowsCombatComponent`** to your character.
2. Create a **DataTable** using `FAttackRow` to define attack montages and properties.
3. In your animation montages, add the provided **combat notifies** (e.g., `UDamagePeriod`, `UInputDeadZone`).
4. Use **`StartAttack`** or other exposed Blueprint functions to trigger combat actions.
5. Bind to the component’s events (e.g., **OnAttackStarted**, **OnAttackEnded**) to react in Blueprint.

---

## 📖 Documentation
- [API Reference](API)
- [Fighting Style](FightingStyle.md)
- Data Types (coming soon)
- Blueprint Library (coming soon)
- Anim Notifies (coming soon)

---
