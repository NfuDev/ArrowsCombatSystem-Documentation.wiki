# UArrowsCombatComponent — API Reference

The `UArrowsCombatComponent` provides combat logic for characters, including attacking, blocking, taking damage, poise, and execution logic.  
All functions listed here are exposed to Blueprint.

---

| Function | Description |
|----------|-------------|
| **PreformAttack(int32 AttackTypeIndex, bool PreformExecutionIfAvailable)** → `bool` | Attempts to perform an attack based on the selected attack type index. If `PreformExecutionIfAvailable` is true, will trigger an execution attack if the target is in an executable state. Returns `true` if the attack starts successfully. |
| **InitalizeComponentForAI()** → `void` | Prepares the combat component for AI-controlled characters (e.g., sets up default values or AI-specific logic). |
| **GetMaxHealth()** → `float` | Returns the character’s maximum health value. |
| **GetCurrentHealth()** → `float` | Returns the character’s current health value. |
| **GetMaxPoise()** → `float` | Returns the character’s maximum poise (stability before being stunned). |
| **GetCurrentPoise()** → `float` | Returns the character’s current poise value. |
| **GetDamageAmount()** → `float` | Returns the current damage value this component will apply on a successful hit. |
| **SetDamageAmount(float NewValue)** → `void` | Sets the base damage amount this component will apply. |
| **GetPoiseReductionAmount()** → `float` | Returns how much poise will be reduced on a successful hit. |
| **SetPoiseReductionPerHit(float NewValue)** → `void` | Sets the poise reduction applied per hit. |
| **SetFightStyle(UFightingStyle* NewStyle)** → `void` | Assigns a new fighting style to this component, changing available attacks and combos. |
| **IncreaseHealth(float Addition)** → `void` | Increases current health by the given amount (without exceeding max). |
| **SetCurrentHealth(float NewValue)** → `void` | Sets the current health directly to a specific value. |
| **IncreasePoise(float Addition)** → `void` | Increases current poise by the given amount (without exceeding max). |
| **SetCurrentPoise(float NewValue)** → `void` | Sets the current poise directly to a specific value. |
| **GetIsStunned()** → `bool` | Returns `true` if the character is currently stunned. |
| **GetIsDead()** → `bool` | Returns `true` if the character’s health has dropped to zero and they are considered dead. |
| **GetStunDuration()** → `float` | Returns how long the stun effect lasts when triggered. |
| **SetStunDuration(float NewValue)** → `void` | Updates the stun duration value. |
| **SetPoiseRegenSpeed(float NewValue)** → `void` | Sets the rate at which poise regenerates over time. |
| **GetIsBeingDamaged()** → `bool` | Returns `true` if the character is currently taking damage (e.g., during a damage montage). |
| **GetIsAtacking()** → `bool` | Returns `true` if the character is currently performing an attack. |
| **GetIsBeingExecuted()** → `bool` | Returns `true` if the character is currently in an execution sequence. |
| **GetBlockingPhase()** → `EBlockingStage` | Returns the current blocking phase (e.g., not blocking, normal block, parry window). |
| **SetNewParryWindow(float NewValue)** → `void` | Sets the length of the parry window when blocking. |
| **SetMaxChainableAttackNumber(int32 NewValue)** → `void` | Sets how many attacks can be chained together in a combo. |
| **SetIsBlocking(bool bIsBlocking, ECriticalBlockBehaviour CriticalBlockBehaviour)** → `void` | Enables or disables blocking. If enabled, determines whether critical block behavior is active. |
| **GetHitActorsForDamagePeriod(...)** → `TArray<FHitResult>` | (Event) Called during an attack’s active damage window to determine which actors are hit. Must be implemented in Blueprint. |
| **ExtraCanAttackCondition()** → `bool` | (Event) Overrideable condition to determine if an attack can start. Default returns true. |
| **ExtraCanBeDamageCondition()** → `bool` | (Event) Overrideable condition to determine if the character can currently take damage. Default returns true. |
---
