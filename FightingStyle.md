# UFightingStyle Wiki

This page documents all properties of the `UFightingStyle` asset, including nested structs, with explanations suitable for users working in the editor.

---

## Preview

<details>
<summary>PreviewMesh</summary>

- Skeletal mesh used to preview this fighting style in the editor.  
- Only relevant for visualization purposes.

</details>

---

## Attacks

<details>
<summary>AttacsTypes</summary>

Defines the different types of attacks (e.g., punches, kicks).  
AttackTag is used for chaining attacks, not reactions.

### FAttackType Members

<details>
<summary>AttackInput</summary>

- Input action that triggers this attack type.

</details>

<details>
<summary>AttackTag</summary>

- Unique tag used to identify this attack type for chaining attacks.

</details>

<details>
<summary>AttacksList</summary>

- List of animation montages associated with this attack type.

</details>

</details>

<details>
<summary>ModifiedAttacks</summary>

Keys that, when pressed, change attacks (e.g., pressing up arrow changes punches to high kicks).

### FAttackModifire Members

<details>
<summary>ModifierAction</summary>

- Input action that activates this modifier.

</details>

<details>
<summary>ModifierAttackListsWrapper</summary>

- List of modifier definitions applied per attack type.

#### FModifierAttackListsWrapper Members

<details>
<summary>AttackTag</summary>

- Attack type tag this modifier applies to.

</details>

<details>
<summary>AttacksList</summary>

- Animation montages applied when this modifier is active.

</details>

</details>
</details>

<details>
<summary>Attack Chains</summary>

**DisplayName:** Attack Chains  

Defines chains of attacks using tags from `AttacsTypes`.  
Animations will follow the sequence of tags instead of default attacks.

</details>

<details>
<summary>QuickKeysMap</summary>

- Maps input actions to quick pattern keys for dynamic binding.

</details>

<details>
<summary>QuickPressPattrenAttacks</summary>

- Defines quick press patterns that must be completed as a whole (e.g., punch, punch, kick).  
- If sequence is performed correctly within the dead zone timing, it overrides the current attack with the defined montage.

</details>

</details>

---

## Hit Reactions

<details>
<summary>HitReactionType</summary>

Determines how hit reactions are selected:

- **TagBased:** Reaction is determined by animation tag. Rotate-to-face-attacker only works with this type.  
- **Hybrid:** Reaction is angle-based, with four directions per attack tag.

</details>

<details>
<summary>HitReactions</summary>

Used when **HitReactionType = TagBased**.  
Maps each attack ID from `DamagePeriod` notify to a specific hit reaction montage.  
Allows different characters to react differently to the same attack.

</details>

<details>
<summary>HybridHitReactions</summary>

Used when **HitReactionType = Hybrid**.  
Maps each attack ID to a `FHybridReaction` struct, accounting for attack angle.

### FHybridReaction Members

<details>
<summary>HybridReaction</summary>

- Maps attack direction (Forward, Right, Backward, Left) to the montage that should be played.

</details>

<details>
<summary>ContainsReactionForDirection(Direction)</summary>

- Checks if a reaction exists for the given direction.

</details>

<details>
<summary>GetReactionForDirection(Direction)</summary>

- Returns the montage for the given attack direction.

</details>

</details>

---

## Executions

<details>
<summary>ExecutionsAttacks</summary>

Defines execution attacks that usually require a special button.  
Conditions like stun or distance must be met for execution to succeed.

### FExecutionWrapper Members

<details>
<summary>ModifierAction</summary>

- Optional input to trigger execution.

</details>

<details>
<summary>ExecutionMontage</summary>

- Montage played for this execution attack.

</details>

<details>
<summary>ExecutionTag</summary>

- Tag used to define the reaction for this execution.

</details>

<details>
<summary>bRotateTargetToFaceForExecution</summary>

- Whether the target rotates to face the attacker during execution.

</details>

<details>
<summary>ExecutionerRelativeLocation</summary>

- Location where attacker will snap to perform the execution.

</details>

<details>
<summary>StandingDirection</summary>

- Required attacker direction relative to target for execution to be valid.

</details>

<details>
<summary>StandingDistance</summary>

- Maximum allowed distance to perform this execution. Actual distance must be ≤ StandingDistance.

</details>

</details>

<details>
<summary>ExecutionReactions</summary>

- Maps execution tags to `FHybridReaction`.  
- Allows directional reaction montages to play in sync with execution attacks.

</details>
