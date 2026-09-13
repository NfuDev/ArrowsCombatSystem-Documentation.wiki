# 🛠️ Combat Notifies

## InputDeadZone
_Defines dead inputs zone to prevent spamming attacks during combo timing._
| Property / Member | Description |
|-----------------|-------------|
| `BroadCastIntentions` | defines the behavior of attack intentions. |
| `bAllowBroadcastingIntentions` | if this notify should broadcast the attack intentions. |

> ## the attack intention is sent to the target to notify him with an incoming attack, this have two modes
> 1- is Initial Warning , which is done as soon as the attack animation is started, this can be used for UI indicator for the player to react to 
> or even enemies , it gives time to react. not like the other type.

> 2- is Pre-Damage Impact, and this is called just right before we give damage to the target after the tracing shapes hit it , so he can preform a parry
> or a roll or what ever , my goal with separating like this so that `initial Warning` can be used for slow attacks or UI indicators and the `pre-Damage` for critical counters and so on, currently we don't have a built-in counter attack but you can trigger ones your self on the proper delegate `OnPreformedParry` which is also where you would play the parry animation depending on the attack info that is passed to you.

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

## DefenseDuration
_this defines the immunity duration from a parry or a roll or a dodge , use this in those type of animations_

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

## CombatFacingControl
_enforces attacker to rotate to face certain direction during attacks , you can use this instead of root motion if you want enemies like the witcher style where they attack and rotate towards you or you towards your input direction and let the root motion moves you in the attack direction or you can have both running together , note that this notify will override the warping rotation when it is running so that the motion warping will only warp location and once this notify is done if there was remaining time in the motion warping notify it will resume warping to target location and rotation._

| Property / Member | Description |
|-----------------|-------------|
| `RotationFaceOnNotifyEnd` | this option means that you want the rotation to lerp 0-1 from current to facing direction and when the notify is ended you are sure that the facing direction is on that direction for sure. useful for enemies that you want them to rotate when they start attacking and you have the notify end just before the damage starts so that you are sure they are not swinging randomly, this also assumes that the target rotation is not going to change and even if it's changed it will not react to it and will go to what ever value it was when the notify started. or if you left it as false then the notify will make the current rotation to keep chasing the target rotation even if the target rotation is changed. |
| `Disable For AI` | if true this notify won't work on AI enemies ,this if you have shared animations between the player and some enemies and you want different behaviour on them , so that you can maybe put two of this notify on the same animation so that one works for the player and it has it's own player's settings and the other will work for the enemy.|
| `Disable for player` | same thing for disable for AI |
| `Facing Speed` | used for the second type of facing described in the `rotation face on notify end` if we are chasing some target value how much is the chasing speed. but if we used the first type for facing then how fast is defined by how short the notify duration is, so if the notify is 5 frames only then you will face the target direction in 5 frames only. |

---

## CombatMotionWarping
_Custom motion warping notify for the combat system._

| Property / Member | Description |
|-----------------|-------------|
| *(inherits from `UAnimNotifyState_MotionWarping`)* | Contains warping logic and can bind to custom events. Replaces Unreal Engine default motion warping if needed. |
| *Override Movement Mode* | if the motion warping has some elevation we need to set movement mode to flying and to give you a short cut to fix this, set this to true when the notify i used for an animation that the character will jump and do stuff on air. make sure to untick the ignoreZ option if you are planning to use this. |

---