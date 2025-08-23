Arrows Combat Plugin

Arrows Combat is a flexible combat framework for Unreal Engine, built as a plugin.
It provides a modular system for attacks, combos, hit reactions, executions, and animation-driven combat logic — all fully exposed to Blueprints.

✨ Features

Attach UArrowsCombatComponent to any character to give it combat capabilities.

Define attacks and executions via Fighting Style Asset.

Supports combos, input buffering, and reaction syncing.

Provides Blueprint utility functions through UArrowsCombatBlueprintLibrary.

Includes a set of custom AnimNotifyStates for handling input dead zones, damage periods, reactions, and execution syncing.

Integrated with Unreal’s Motion Warping system for smooth combat-driven root motion.

📦 Installation

Copy the ArrowsCombat plugin folder into your project’s Plugins/ directory.

Enable Arrows Combat in the Plugins menu inside Unreal Editor.

Restart the editor.

🚀 Quick Start

Add a UArrowsCombatComponent to your character.

Create a DataTable using FAttackRow to define attack montages and properties.

In your animation montages, add the provided combat notifies (e.g., UDamagePeriod, UInputDeadZone).

Use StartAttack or other exposed Blueprint functions to trigger combat actions.

Bind to the component’s events (e.g., OnAttackStarted, OnAttackEnded) to react in Blueprint.

📖 Documentation

Combat Component
 – Main runtime system

Data Types
 – Structs & Enums

Blueprint Library
 – Helper nodes

Anim Notifies
 – Animation-driven combat logic

🔗 License

Copyright © 2025 Arrows Interactive Systems
Licensed under MIT (or whichever you want).
