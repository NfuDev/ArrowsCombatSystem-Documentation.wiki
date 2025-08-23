# Setting up regular attacks 
<img width="1101" height="574" alt="image" src="https://github.com/user-attachments/assets/1b79f864-8f2c-420e-857b-83a8447ce66a" />

in the attacks types array you can define different types and associated buttons to trigger them , like `Light Attacks` and `Heavy Attacks`.
here i decided to make `punches` and `kicks`, this tag is used later for chaining attacks.
once you set the input button and the attack tag then you define a list of attacks to use for the combo (e.g `light attack combo' and so on)

---
## Attacks modifier 
<img width="1099" height="379" alt="image" src="https://github.com/user-attachments/assets/5b796bbb-ad0c-4f40-9e1d-41576da5fd07" />

the modifier takes an attack tag and a list of attacks , and an input action to alter the combo path when this button is pressed and the combo will
continue using the remaining of this list as long as the modifier button is pressed.

<img width="1420" height="555" alt="image" src="https://github.com/user-attachments/assets/2c5f9013-fc57-4ceb-a6b7-3770ac19e6e1" />

in the diagram above it shows how this thing works in a higher level , for now ignore the `PressPatternCheck` until we reach that part in the system.

---
## Chain Attacks 
the `AttackTag` you defined earlier in the regular attacks lists , are used here to define special attacks that occur in certain sequences 
in this map you define the sequences and what attack to play if this is detected.

<img width="1085" height="116" alt="image" src="https://github.com/user-attachments/assets/ec9a7a6c-fd23-4b69-be92-bfe82e43ac38" />

---
## Quick Press Pattern 

here we define a key vs input , and then you can chain those keys together to make special attacks.
the difference between those two is this has a window if you managed to do the pattern within this window it will happen other wise wont
but the chained attacks needs each attack to be executed (no need to reach the end but the point that allows to chain another attack in a combo)

<img width="1088" height="317" alt="image" src="https://github.com/user-attachments/assets/bb843e12-2b94-415a-a832-34c79f57d4a9" />
 
this is the quick pattern window you set this in "CombatComponent->Settings"

<img width="547" height="280" alt="image" src="https://github.com/user-attachments/assets/4bc45cee-07d7-4fc5-94f1-9074bb872de9" />

---

## Hit Reactions
the reactions has two types , by `tag` or `by angle and distance`, and by tag it uses the damage tag to decide what to play as a reaction of specific atack.

<img width="1066" height="250" alt="image" src="https://github.com/user-attachments/assets/4382d985-3984-4774-a96a-2c98bb6fbe27" />

the damage tag is set here in the damage period notify that you must have in each attack.
<img width="1080" height="574" alt="image" src="https://github.com/user-attachments/assets/e4ccdc66-ab60-4288-b4dd-4fac7cc11432" />


---
# Executions 
this is the special attack that is preformed if the target is `stunned`  and here how it is set.
* set the input action.
* set the execution animation.
* set a tag for it , this tag is used to define the execution reaction later.
* set wither to rotate to face the target or not , useful if the special attack requires synced animations (special attack and reaction)
so they play together from correct places , and talking about places also you set the relative location from the target to snap to before playing the special attack.
* set the rules in which this special attack should be executed , the direction defines where the attacker should be standing relative to the target 
here it says `forward` means infront of the target it uses a spectrum of 45 degrees , and then define the distance away from the target 
if the actual distance is less or equals to this defined distance the attacker will preform special attack.
 
<img width="1062" height="645" alt="image" src="https://github.com/user-attachments/assets/b51ca16d-633a-4292-963a-1ad4f4de72b3" />

## Execution Reactions 
define a reaction for each direction that `Special Attack` is used on the owner of this fighting style.

<img width="1108" height="347" alt="image" src="https://github.com/user-attachments/assets/92733490-faae-43d2-8b2a-b838f7fd2675" />

---
# Required implementations

this is required to be implemented for the hit detection to work , here you can have your own tracing logics and send back the results to the combat component, in this example i used the attack tag to find a socket to trace from.
how:
* i added sockets in my skeletal mesh with same names as the attack tag in the damage period (this as we defined earlier this is the damage tag)
* used the attack tag in this function to find a socket location to trace from.

the attack type will give you what type of attack is being used like a punch or a kick or what ever tags you have in the main fighting style
<img width="1520" height="680" alt="image" src="https://github.com/user-attachments/assets/2ee44b3c-0ec0-4856-a7b2-e4427cdcd04b" />
 
# Overridable 

this one is optional, you can use to add extra conditions for attacking not only the conditions the system has, so you can make it so if you don't have a <b>sword equipped to not be able to attack with a sword fighting style</b>
<img width="1463" height="618" alt="image" src="https://github.com/user-attachments/assets/4f346f1e-1aee-4f77-a091-2a79f978dce1" />
