# How exactly do I use it on my server?
If you are in Creative Mode, this modification does not affect you in any way. Debug Stick works as intended.

Usually in Survival Mode you can't use Debug Stick, but with this mod installed this restriction is gone.

***

# How do I get Debug Stick in Survival?
To obtain Debug Stick you need to craft it with 1x Stick and 1x Chorus Fruit:
![image](https://user-images.githubusercontent.com/74768376/176159641-d100db1c-fc94-4ca9-86f6-c07acbd0ae9e.png)

***

# How to use Debug Stick?
Debug Stick has to modes: "Selecting" and "Modifying".
To _Modify_ the property of chosen block, press [Use](Right Button Mouse) with Debug Stick in hand on that block.
To _Select_ another property for modifying, press [Sneak](Shift) + [Use](Right Button Mouse)  with Debug Stick in hand on chosen block.

***

# How to customize abilities of Debug Stick?
Debug Stick has a few setting that you can customize in config file.
To do that, got to _../config/SDS.json_ and open that file.

Let's go through all parameters you can customize:
> **Messages**
> > There are 3 messages that the player can see while using debug Stick
> > "nomodify" - What player sees when trying to modify a block that is forbidden to be modified (or could not be modified in the first place)
> > "select" - What player sees when selecting new property
> > "change" - What player sees when modifying chosen property
> **Whitelist**
> > If you did not specify any behavior for a block, the decision to modify it or not will be determined by "whitelist" variable. If it is set to **True**, then any unspecified block will not be able to be modified.