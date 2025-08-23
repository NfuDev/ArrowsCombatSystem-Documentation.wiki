# FightingStyle Wiki

This page documents all properties of the `FightingStyle` asset, including nested structs, with explanations suitable for users working in the editor.

---

## Preview

| Property | Description |
|----------|-------------|
| PreviewMesh | Skeletal mesh used to preview this fighting style in the editor. Only relevant for visualization purposes. |

---

## Attacks

| Property | Description |
|----------|-------------|
| AttacsTypes | Defines the different types of attacks (e.g., punches, kicks). AttackTag is used for chaining attacks, not reactions. |

### AttackType Members

| Property | Description |
|----------|-------------|
| AttackInput | Input action that triggers this attack type. |
| AttackTag | Unique tag used to identify this attack type for chaining attacks. |
| AttacksList | List of animation montages associated with this attack type. |

| Property | Description |
|----------|-------------|
| ModifiedAttacks | Keys that, when pressed, change attacks (e.g., pressing up arrow changes punches to high kicks). |

### AttackModifire Members

| Property | Description |
|----------|-------------|
| ModifierAction | Input action that activates this modifier. |
| ModifierAttackListsWrapper | List of modifier definitions applied per attack type. |

#### ModifierAttackListsWrapper Members

| Property | Description |
|----------|-------------|
| AttackTag | Attack type tag this modifier applies to. |
| AttacksList | Animation montages applied when this modifier is active. |

| Property | Description |
|----------|-------------|
| Attack Chains | Defines chains of attacks using tags from `AttacsTypes`. Animations will follow the sequence of tags instead of default attacks. |
| QuickKeysMap | Maps input actions to quick pattern keys for dynamic binding. |
| QuickPressPattrenAttacks | Defines quick press patterns that must be completed as a whole (e.g., punch, punch, kick). Overrides the current attack if sequence is correct. |

---

## Hit Reactions

| Property | Description |
|----------|-------------|
| HitReactionType | Determines how hit reactions are selected: TagBased uses animation tags; Hybrid uses attack angle with four directions. |
| HitReactions | Used when HitReactionType = TagBased. Maps each attack ID from DamagePeriod notify to a specific hit reaction montage. |
| HybridHitReactions | Used when HitReactionType = Hybrid. Maps each attack ID to a HybridReaction struct, accounting for attack angle. |

### HybridReaction Members

| Property | Description |
|----------|-------------|
| HybridReaction | Maps attack direction (Forward, Right, Backward, Left) to the montage that should be played. |
| ContainsReactionForDirection(Direction) | Checks if a reaction exists for the given direction. |
| GetReactionForDirection(Direction) | Returns the montage for the given attack direction. |

---

## Executions

| Property | Description |
|----------|-------------|
| ExecutionsAttacks | Defines execution attacks that usually require a special button. Conditions like stun or distance must be met. |

### ExecutionWrapper Members

| Property | Description |
|----------|-------------|
| ModifierAction | Optional input to trigger execution. |
| ExecutionMontage | Montage played for this execution attack. |
| ExecutionTag | Tag used to define the reaction for this execution. |
| bRotateTargetToFaceForExecution | Whether the target rotates to face the attacker during execution. |
| ExecutionerRelativeLocation | Location where attacker will snap to perform the execution. |
| StandingDirection | Required attacker direction relative to target for execution to be valid. |
| StandingDistance | Maximum allowed distance to perform this execution. Actual distance must be ≤ StandingDistance. |

| Property | Description |
|----------|-------------|
| ExecutionReactions | Maps execution tags to HybridReaction. Allows directional reaction montages to play in sync with execution attacks. |
