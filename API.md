# Functions Calls Reference

The `ArrowsCombatComponent` provides combat logic for characters, including attacking, blocking, taking damage, poise, and execution logic.  
All functions listed here are exposed to Blueprint for you to use.

---

| AI Function | Description |
|----------|-------------|
| **PreformAttack(int32 AttackTypeIndex, bool PreformExecutionIfAvailable)** → `bool` | Attempts to perform an attack based on the selected attack type index. If `PreformExecutionIfAvailable` is true, will trigger an execution attack if the target is in an executable state. Returns `true` if the attack starts successfully. use with enemy AI only. |
| **InitalizeComponentForAI()** → `void` | Prepares the combat component for AI-controlled characters (e.g., sets up default values and AI-specific logic). |
| **SetModifirePressed(`int32 index`, `Pressed?`)** → `void` | Call to simulate modifier key pressed, `index` is the index for the modifier which you want to activate, and `Pressed` to choose to press or release a modifier. |
| **PreformQuickPatternAttack(`FName Pattern`)** → `void` | Called to directly play an animation from the quick press pattern attacks list, `Pattern` is the selected pattern which you want to use. |
| **SetEnemyTarget(AActor NewTarget)** → `void()` | set the target that this enemy should be attacking. |
| **GetCurrentEnemyTarget()** → `AActor*` | get the current target so you can check if it's dead or not and decide what to do in the state tree |
| **DoingActionProbability(`float Probability`, `EActionProbability& Branches`)** → `void` | Evaluates a probabilistic decision and routes execution accordingly. Given a Probability value (0–100), this function performs a random roll and triggers the corresponding execution branch: "Do"    → if the roll falls within the specified probability. "Dont"  → otherwise. Example usage: If an AI has a 50% chance to parry when attacked, pass 50.0f and implement the parry logic in the "Do" execution branch. |
| **ArrowsEnemyAIAttack(`UObject* WorldContext`, `UArrowsCombatComponent* CombatComponent`, `int32 AttackTypeIndex`, `int32 AttacksCount`, `bool CancleWhenHit`, `bool PreformExecutionIfAvailable`)** → `UArrowsCombatEnemyAttack*` | Initiates a controlled sequence of AI attacks or simulated input presses. Executes a specified number of attacks (`AttacksCount`) using the given `AttackTypeIndex`. If `PreformExecutionIfAvailable` is true, execution attacks will be triggered when possible. `CancleWhenHit` determines whether the sequence is interrupted when the AI receives damage—disable it for uninterrupted behaviors (e.g., boss attacks). Can be used as an alternative to manual repeated calls (timers, notifies) for driving combo chains. Returns a handler object for the active attack sequence that can be used to cancel the sequence by calling Cancel Attacks. `the function is static function you don't get it by pulling from combat component reference but search directly by right click on empty graph`. the node will return cancel report enum so you can finish the state tree state properly for each case., hover over the enum entries to see when each case happens.|

> **ArrowsEnemyAIAttack**
<img width="909" height="667" alt="image" src="https://github.com/user-attachments/assets/2fa376fa-a2c0-4f86-b6ee-08254ac09c0e" />


> ** AI preform attack chains
>
> this allows the enemy to do attack switching between different attack types ,like do a punch then a kick then punch or what ever
> you can do this also in the other node by calling set attack type index during the node execution but this one is meant to be a more
> straight forward way to do this.
<img width="885" height="504" alt="image" src="https://github.com/user-attachments/assets/55b49d1b-e922-4da1-8567-247c96b270b1" />

> or you can also have them in an array in some attack state in your enemy state tree and the enemy can select randomly or according to enemy phase

<img width="704" height="166" alt="image" src="https://github.com/user-attachments/assets/8f20293e-8e38-4049-af0b-ac2af7a0e4aa" />

> you can have one attack type called phase1 and it has let's say 10 attacks you can use the other node and provide phase1 or phase2 attack indexes 
> and say how much attacks the enemy should do, and he will do them in sequence but if you want him to jump around from type to type you use the new node

---

> **Note**
>  
> All getter functions listed below are **BlueprintImplementableEvents**.  
> This allows you to bind them to **custom health attributes**, such as GAS-based
> health, stamina, poise, or any other gameplay-specific system.

| Function | Description |
|----------|-------------|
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
| **TryApplyDamageToTraceTargets(...)** → `void` | Call after your custom trace logics if you are not using the damage period for damage handling good for using third party tools for tracing like `MeleeWeaponDamageSystem` which has a pretty cool collision detection that's has custom tick to never miss targets in animations that has fast motion. |
| **TryApplyDamageToTraceTargets(...)** → `void` | [use for single hits] Call after your custom trace logics if you are not using the damage period for damage handling good for using third party tools for tracing like `MeleeWeaponDamageSystem` which has a pretty cool collision detection that's has custom tick to never miss targets in animations that has fast motion. |
| **ApplyDamageToTarget** | this won't try to damage but will applly the damage directly on that target, takes in a reaction tag that is going to be selected from the reactions list on the fighting style, and is meant to actually hurt targets when they got damaged by external stuff like bullets or range attacks and spells from other systems in your game not the combat system.|
| **ExtraCanAttackCondition()** → `bool` | (Event) Overrideable condition to determine if an attack can start. Default returns true. |
| **ExtraCanBeDamageCondition()** → `bool` | (Event) Overrideable condition to determine if the character can currently take damage. Default returns true. |
| **ForceStunOwner()** → `void` | Forces the owning actor into a stunned state for a specified duration. Intended for scripted or non-standard stun scenarios where normal gameplay mechanics (e.g., parry) do not apply. For example: `Boss mechanics (e.g., destroying crystals to trigger a stun phase)` `Custom events that should guarantee a stun regardless of player interaction` Use this to explicitly override conditions and enforce a stun on the owner. |
| **ResetCombatStates()** → `void` | use to reset the combat states , this is useful when you have some animations that are played from your side and they might interrupt the combat animations and might prevent some notifies from ending , so call this to make sure the combat system is not going to get stuck due to this. |
| **GetNearTarget(...)** → `AActor*` | use to preform custom check for targets like if you want to trace and find a target that you want to do aim lock on. it does all the checks needed, checking near and doing cone checks. |
| **PlayActionMontage(..)** → `void` | plays montages and replicate them and takes into account network delays , this is meant to do actions like rolling and dodging animations or even parry animations when you react to `onPreformParry` delegates , since using `play montage` that unreal provides it will play only on single player or you will have to make some events for RPC the montage, this is meant to handle this so you don't have to.|
| **RegisterModifierCondition(...)** → `void` | used with modifires that you defined to have condition based execution and not input base, you will pass a condition function here along side the modifire tag from the fighting style `the functions names list is contextual , it list's the functions on the graph that "RegisterModifierCondition" is called in so if you call this in your combat component it will list the functions there, and if you called this on the character event graph like getting combat component and then pull string and call this function, it will list all boolean functions that created by this node's function pin.` |
| **RegisterExecutionCondition(...)** → `void` |  used for finishers and executions that you set the boolean for use conditions , so that they don't require stunned target. this one requires a function that takes in an [ Actor ] as a target and returns a [ Boolean ] for if we should preform the execution or not `like should we back stab or not.` the system will pass the target for you and you do your logics and checks for if the conditions are met or not and pass back the boolean to the system. |
| **HandleCustomExecutionResult(...)** | if you are using custom execution and you probably going to use contextual animation to do the execution but that could do some checks and say it failed to start the contextual animation scene, or what ever reason that makes it not to preform any action , in that case you will call this function to say hey the custom exection was not handled and the system should account for this so you won't get stuck at a combat state., you pass true only if you managed to run your custom execution attacks and false if other wise. like if a take down conditions are not met then the take down will not happen (in your logics) so you tell the system that we failed to do the custom thing please do the system thing now. this assumes the execution has the same input as one of the attacks and if not then use the attack `ExplicitAttackTag` to use what ever one you want this will also override the attack type that uses the same execution input, `the idea is that if an execution has the same input as one of the attack types they will get linked internally and handle the on input pressed for them together while the execution takes priority on the inputs events but if the execution has custom input something like god of war 2 when you attack by the square button and when an enemy is stunned you finish him by pressing the circle button here the attack button and the execution button were different but incase they are the same we link them , but if you want to override that just pass an attack tag and this will be chosed to play if the custom execution didn't work like conditions failed. like the custom execution delegate was sent to the character and when you handled it as a take down the conditions were not met the enemy spotted you so you can't take him down or the enemy had higher level than you so you can't take him down, so you call this to tell the system okay just attack.`|
| **WaitForComponentInitialization()** |  use in begin play to make sure that anything in the component begin play you want is going to happen after the fighting style has been set and the component is initialized, like if you want to register conditional functions that are not in the character you need to use this to make sure the place that want to bind the conditions is doing the binding after the component has be initialized, like if all the conditions are in the component class that you made if you wanted all the combat logics to be there and didn't want to have any logics in other places, so that you can reuse the component everywhere , this is useful in that case, `also note that it is recommended to do the binding in begin play somewhere so that the modifiers or the executions be available from the get go , but it is not a big deal if you called the register conditions late in the game , the only thing is that all of the conditionals (executions or modifiers) won't be useable until that point. |
| **GetTargetRelativeWhereAbout(..)** → `Direction` |  returns where a Actor2 is relative to Actor1,  if Actor2 is infront of Actor1 you get the result "forward" no matter where the Actor2 is facing., the only matter is where Actor1 is facing.|
| **DoActionProbability(..)** | called to do actions by chance like dodge by chance when getting attack intentions from the attacker , saying 5 out of 10 attacks we dodge and so on|
| **CancelActiveAttack()** | called to cancel an active attack montage instead of using [MontageStop] from the animation blueprints ,this is to make sure we set the combat flags properly and not get stuck on any state. `NOTE : this function doesn't support multiplayer , you will need to RPC this manually so you cancel in all connected clients too.` |
| **OnDamagePeriodStarted_Cosmatic()** | called for cosmatic events like starting or ending the swing VFXs or play sounds and so on , this is called for all instances clients or servers so you need to check has authority to prevent playing VFX on a dedicated server.|
| **OnDamagePeriodEnded_Cosmatic()** | same as started |
| **CalculateWarpingPoint(..)** | the point and the rotation the attacker warps to for this target. the default is the target root location, with the attacker facing it. override it for your own logic (an offset, a stop distance, a socket...). it runs on the attacking client AND on the server, which uses it to validate what the client sent, so only use information the server also has (the target, your own settings).|

---

> **RegisterModifierCondition**
<img width="494" height="514" alt="image" src="https://github.com/user-attachments/assets/98e1b280-208d-4f36-820f-e64655d31804" />

> Settings on fighting style

<img width="947" height="456" alt="image" src="https://github.com/user-attachments/assets/fc06c8ba-664e-40c4-ae8e-ea275cc64602" />


> you can press the pencil to edit the selected function , or you can press create new condition function to created from here or just create a function normally., the function should return a boolean and you can use it like if on air you can automatically modify the light attacks to on air attacks something like hack and slash games for example devil may cry.
---

> **RegisterExecutionCondition**

<img width="537" height="419" alt="image" src="https://github.com/user-attachments/assets/d8c0e8e0-3bdf-4e3f-a011-a5a064a34b16" />

> Setting in the fighting style

<img width="798" height="287" alt="image" src="https://github.com/user-attachments/assets/76d88932-6d78-46eb-9feb-22dd2b2081ce" />

> you can use custom execution option or regular one but the custom execution is recommended for multiplayer support. the input action can be any input, and if that input is pressed we don't check for stunned target but we use the condition you registered for this execution (back stab) and if it's true we preform that execution (back stabbing `darksouls` style) or what ever animation you have that is what guiding the combat looks. and if you have same inputs as the attacking inputs the execution checks will happen before the attacks starts so it gets priority over the normal attacks.

---

> **WaitForComponentInitialization**

<img width="1003" height="513" alt="image" src="https://github.com/user-attachments/assets/4fe9474a-e3ab-4f90-81a3-dff461bdb36f" />

---

# Properties

The `ArrowsCombatComponent` has several properties exposed in the editor under the "Settings" category. These allow you to customize its behavior without changing any code.

---

## Core & Style
These properties define the fundamental assets and attributes used by the component.

| Property | Description |
|---|---|
| **FightingStyle** | The `FightingStyle` asset that dictates the character's available attacks, combos, and combat animations. |
| **BodyAttributes** | The `BodyAttributes` asset that defines core stats like maximum health and poise. [Deprecated, now we use overridable functions to help integrate with GAS attributes.] [DEPRECATED]|

---

## Targeting & Filtering
Configure how the component finds and selects targets for attacks.

| Property | Description |
|---|---|
| **TargetFilterType** | defines how we are filtering the targets. |
| **TargetExecutionPolicy** | defines how executions are handled in different scenarios. |
| **DistanceToTraceForTargets** | The maximum distance the component will trace forward to find potential targets. |
| **GeneralDirectionWidth** | The width of the cone trace used for finding targets. This trace is always oriented towards the player's input direction. |
| **TargetsObjectType** | An array of enums that specifies which physics object types should be considered valid targets. |

---

## Damage, Poise & Status
Properties related to dealing and receiving damage, poise, and stun effects.

| Property | Description |
|---|---|
| **DamageAmount** | The base amount of damage this component's attacks will deal on a successful hit, can be updated at runtime see the (API). |
| **PoiseReductionPerHit** | The amount of poise damage an attack will inflict. When a character's poise reaches zero or below the critical percentage defined in the body definition , they become stunned. |
| **PoiseRegenSpeed** | The rate at which poise regenerates per second after the initial delay. |
| **PoiseRegenInitialDelay** | The delay after taking poise damage before poise begins to regenerate. |
| **StunDuration** | The time the character remains stunned after their poise is broken. |
| **bRotateToFaceAttacker** | If `true`, the character will automatically rotate to face their attacker upon taking damage. This is useful if you only have forward-facing hit reaction animations. |
| **UseCustomExecution** | used to define if you want to let the system choose the exection montage and align the targets and the attacker or use custom method if true then the system will not check for any thing but passes the targert in the "OnOwnerPreformExecution" Event. make sure if used any custom animations to use proper execution notifies. |

---

## Attack Movement & Rotation
Control how character movement and rotation are handled during attacks.

| Property | Description |
|---|---|
| **bUseInputDirectionToDirectAttack** | If `true`, attacks are aimed based on the player's input direction rather than the character's current facing direction. |
| **OrientAttackToInputs** | If `true`, the character can be rotated using player input during an attack animation. This allows for more dynamic aiming while locked in an attack. |
| **bIgnoreRootMotion** | If `true`, root motion is temporarily disabled at the start of an attack to allow for faster, input-driven rotation. |
| **RootMotionIgnoreTime** | The duration that root motion will be ignored if `bIgnoreRootMotion` is enabled. |
| **bUseCustomMotionWarpingLogics** | If `true`, the component will fire the `PreMotionWarping` and `PostMotionWarping` delegates, allowing you to implement your own motion warping logic. If `false`, the component uses its internal warping logic. |
| **WarpingDistance** | The ideal distance from the target's root to maintain when using the component's internal motion warping logic. |
| **Used for Enemy AI** | set to true to initialize the component for enemey AI. |
| **Use owner as Visual logs context** | if you want the combat logs to be categorized under combat component meaning all instances will show together or you want the logs in the visual logger to appear per character so you can see what the combat state was for that character at that time alone. |

---

## Combat Timings & Chains
Adjust the timing windows for combos, parries, and hit counters.

| Property | Description |
|---|---|
| **QuickPatternDeadZone** | The time window for players to press the next button in a combo sequence. Smaller values require faster input. |
| **ParryWindow** | The time before an attack lands where pressing the block button will result in a parry instead of a normal block. |
| **HitCounterResetDelay** | The time of inactivity before the combo hit counter resets to zero. |
| **MaxAttackChainLength**| The maximum number of attacks that can be chained together in a single combo. |
| **ProbabilityPearls**| doing actions probability pearls, defines how an action is done , used with the "DoActionProbability" you will give a tag like "Combat.ActionsProbabilities.Dodge" tag then you say 5 out of 10 or what ever value you want this is much better than row percentage in the old versions , since that with pure luck you can get many actions in a row but this one is guaranteed to give the action X out of Y times ,and the execution is random so it won't do the same everytime but for sure every Y attacks we will dodge X times.|

<img width="785" height="191" alt="image" src="https://github.com/user-attachments/assets/2274b146-1c14-4996-ac44-2ba36584f3a7" />

<img width="1548" height="652" alt="image" src="https://github.com/user-attachments/assets/82cdd827-3081-40ae-85f2-53e869f876e5" />


---

## Debugging
Visualization properties to help debug targeting and traces. These options have no effect in a packaged build.

| Property | Description |
|---|---|
| **ShowGeneralDirection** | If `true`, draws a debug cone representing the area being checked for targets. |
| **ShowTargetsLines** | If `true`, draws debug lines from the character to all potential targets found within the trace distance. |
| **DebugType** | (`EDrawDebugTrace::Type`) Controls how the debug visualizations are drawn (e.g., for a single frame, for a duration). |

---

# Combat Delegates

| Delegate / Event | Description |
|-----------------|-------------|
| PreMotionWarping [DEPRECATED : implement CalculateWarpingPoint to pass the warping point to the system, we do this for network prediction you don't need to now choose between custom warping method or built in we always go built in but you can calculate your own points, `most important do not change the warping point name in the warping notify`]| Called to prepare motion warping target. Triggered if `use custom motion warping` is enabled. Passes the target actor. |
| PostMotionWarping [DEPRECATED ] | Called to clear motion warping targets. Not needed if `bUseCustomMotionWarpingLogics` is false. |
| OnDamagePeriodStared | Triggered at the start of a damage period. Use to implement custom trace logic, like melee weapon sweeps. |
| OnDamagePeriodEnded | Triggered at the end of a damage period. Use to stop custom trace logic. |
| OnTakeDamage | Called when the owner took damage. Provides the attacker component, hit direction, attack tag, and hit info. |
| OnOnwerStun | Called when the owner's poise reaches critical, putting them in a stun state. Use for custom animation, VFX, etc. |
| OnOnwerStunFinished | Called when the owner regains consciousness after a stun. |
| OnOnwerDied | Called when the owner dies. Use for death animations or ragdoll. |
| OnOwnerGotExecuted | called When the owner get executed, and the execution reaction is finished, execution doesn't mean death, unless the amount of damage was big enough to reduct the remaining health. it means a special attack done when the owner was stunned. |
| OnwerExecutionRactionStarted | Called once the owner starts an execution reaction montage. Useful for preventing AI from attacking during this period. |
| OnSuccessfullHitToTarget | Counts hits on a target. Useful for hack-and-slash hit counters and related boost mechanics. |
| OnHitCounterReset | Triggered when the hit counter is reset. |
| OnAttacksChainUpdated | Called when attack chains are updated. Passes the updated chain as a string. |
| OnGotParried | Called when the owner’s attack is blocked in a critical timing, allowing the target to perform a counter-attack. |
| OnPreformedParry | Called when the owner successfully parries an attack. Passes the parried attack name for animation selection. |
| OnAttackIntention| Invoked at the start of every new attack. Provides complete metadata about the incoming attack, including: the attack's damage radius, its temporary damage tag, and whether the attack is classified as a wide or long strike. `Important: the damage tag provided here is used *exclusively* for parry/dodge logic. It is NOT tied to the reaction system Reaction-by-tag behavior must be defined inside the Fighting Style, this delegate does not participate in that workflow.` `This delegate is typically called on the intended target.` It notifies the target that the owner of this component is about to execute an attack with the specified tag, radius, height (high/low), and shape (wide/long). Targets can use this information to evaluate parry, dodge, or avoidance decisions. Enemy AI is expected to handle this callback as well. |
| OnRegisteredDamageSourceHit | called when the registered damage source component or shapes defined in the damage notify hits something , it returns the list of hits ,this is given to all (server and clients) the intended use was to use it for camera hit shakes and effects on client sides.|
| OnDamageThresholdReached | called if the damage threshold is reached , this is the one you have set in the reactions policy.|
| OnHealthUpdated | called when ever the health is updated, so you can update UI each time and not do a tick checks. |
| OnPoiseUpdated | called when ever the health is updated, so you can update UI each time and not do a tick checks. |

> **Intentions Notes:**
> the on attack intention is called on the target, the target receive this delegate and can check the flags and the tags to decide proper action
> or if the attacker was an enemy then you can use this to spawn indicator widget on the enemy head like sekiro attacks indicators.
> or if the attacker was the player then you can put dodge and perry logics on the boss enemy AI and so on.

<img width="1104" height="759" alt="image" src="https://github.com/user-attachments/assets/be96c66a-ae09-422d-ae86-7d9d08c5d7fd" />

> setting up broadcast intentions on the notify 

<img width="1264" height="634" alt="image" src="https://github.com/user-attachments/assets/a84f5fd8-7b74-4e3a-a7e9-c0abea694995" />

