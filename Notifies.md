# 🛠️ Combat Notifies

## InputDeadZone
_Defines dead inputs zone to prevent spamming attacks during combo timing._

---

## DamagePeriod
_Handles damage ticks and tracing during attack animations._

| Property / Member | Description |
|-----------------|-------------|
| `AttackTag` | Tag representing the attack being performed, used to determine damage logic. |

---

## HitReactionDuration
_Defines duration of hit reactions to prevent spam._

| Property / Member | Description |
|-----------------|-------------|
| *(none)* | This notify is purely for timing; no properties. |

---

## ExecutionReactionSync
_Syncs the execution reaction with the attacker’s execution montage._

| Property / Member | Description |
|-----------------|-------------|
| *(none)* | Triggers the reaction start during executions with charge; no properties. |

---

## ExecutionReactionDuration
_Controls how long the target stays in execution reaction._

| Property / Member | Description |
|-----------------|-------------|
| *(none)* | Starts at the beginning of reaction animation, ends when target regains control. |

---

## CombatMotionWarping
_Custom motion warping notify for the combat system._

| Property / Member | Description |
|-----------------|-------------|
| *(inherits from `UAnimNotifyState_MotionWarping`)* | Contains warping logic and can bind to custom events. Replaces Unreal Engine default motion warping if needed. |
| *Override Movement Mode* | if the motion warping has some elevation we need to set movement mode to flying and to give you a short cut to fix this, set this to true when the notify i used for an animation that the character will jump and do stuff on air. make sure to untick the ignoreZ option if you are planning to use this. |

---