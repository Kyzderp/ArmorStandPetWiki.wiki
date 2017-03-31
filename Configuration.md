This page will attempt to guide you through your ArmorStandPet configuration with more detailed descriptions than the ones in the configuration file. It is recommended to read the file comments to save time and use this page if still unclear.

### debug
If set to true, the plugin will print (a lot of) stuff in console to help debug problems. No need to enable this unless I need a log or something.

### removeDupesOnLoad
If true, when the plugin is loading pets, it will attempt to remove armor stands that may have duplicated due to server crashes or other issues that may have arisen while disabling the plugin. It does this by checking if there are very closeby (within 0.2m) armor stands with the same attributes and equipment as the one about to be loaded, so if you don't have issues with duplication and might have identical armor stands in the same area, you may not want to enable this. /aspetadmin load preserve will override this when true.

### autosave
Time in seconds between automatic saving of pets. Set to 0 for no autosave. Server must be restarted to apply changes to this, /aspetadmin reload will not.

### crossWorldPets
If set to true, mobile pets will follow you across worlds to the Nether and the End. Doormen are unaffected and will remain in the same spot. If set to false, you can have different pets per world.

### hideWhenLogout
If set to true, mobile pets will be hidden when you log out or go to a different world if they are not cross-world. They will be respawned when you join back again. If set to false, they will just stay in the spot they were at when you logged out, visible to other players.

### followRange
Certain pets, such as the Needy Child and Demon, will follow their owner when they get too far from the pet. followRange defines the distance in blocks at which this will trigger; the pet will just sit still until its owner goes out of the range.

### teleportRange
This is similar to the followRange, except that this is the range it takes for the pet to directly teleport to its owner. If the owner goes too far, the pet needs to teleport to catch up.

### targetRange
This is for commands like /aspet hug and /aspet insult that require the pet to go up to another player and execute an action. If the target player is outside of the targetRange, the pet will refuse to do the command because the target is too far away.

### maxSpeed
Players are able to set the speed of their pet using /aspet speed, if given the correct permissions. This is the global limit for how fast they are able to set the speed. Speed is the distance that the pet moves per step; the pet takes a step every 3 ticks (about 1/7 of a second). It defaults to 0.3 when the pet is first created; the larger the speed, the weirder the animation will look.

### minSpeed
Same thing as the maxSpeed, except the minimum instead. This should never be set to 0 or any very small value, otherwise the pet will move very slowly or not at all, causing performance issues because it will take many iterations to get to its target.

### defaultAnnounces
"Announces" are the messages that the pet says when it returns to its owner after being called or following. It chooses randomly from any of the announcements that it has saved. defaultAnnounces are the messages that any pet is initialized with when it is first created; players can then change the announcements by using /aspet announces.

### defaultInsults
Insults are the messages that the pet says when its owner tells it to insult someone using /aspet insult. It chooses randomly from any of the insults that it has saved. defaultInsults are the messages that any pet is initialized with when it is first created; players can then changed the insults by using /aspet insults.

### forceNoBaseplate
If set to true, armor stands will automatically have their baseplates turned off when they are made into pets. If set to false, the armor stand will retain its status.

### forceArms
If set to true, armor stands will automatically have their arms set as visible when they are made into pets. If set to false, the armor stand will retain its status.

# petTypes
These are settings for individual types of pets.

### needychild
The Needy Child follows you around and gets upset when you leave it. In the future, it may also pester you when it's bored.

- **enabled:** Whether to enable the Needy Child pet. If set to false, it will not show up at all in the pet selection GUI.

- **forceSmall:** If set to true, armor stands will automatically become small armor stands when they are made into Needy Child pets. If set to false, the armor stand will retain its status.

### doorman
The Doorman pet stands in the same place that you created it and greets players who come nearby.

- **enabled:** Whether to enable the Doorman pet. If set to false, it will not show up at all in the pet selection GUI.

- **maxRange:** This is the maximum allowed range that the player is allowed to set their doorman's greeting range to, using /aspet greetrange. If greeting range is too large, it doesn't cause performance issues, but doormen will wave at players who are far away.

- **cooldown:** When a player walks within range of a doorman, the doorman will turn to them and greet them. The cooldown is the number of ticks before the doorman will greet the same player again, provided they are still within the radius.

### sillywalker
The Silly Walker pet is inspired by Monty Python's Ministry of Silly Walks sketch. This one still needs some work.

- **enabled:** Whether to enable the Silly Walker pet. If set to false, it will not show up at all in the pet selection GUI.

### demon
The Demon pet just walks and talks strangely.

- **enabled:** Whether to enable the Demon pet. If set to false, it will not show up at all in the pet selection GUI.

# ai
These are the settings for the AI for pathfinding.

### type
Currently, you can only choose from "direct" and "AStar" pathfinding. "direct" is just the same as before; the pet will walk straight towards you, through any walls and obstacles. "AStar" is the new pathfinding that I implemented. It will look for paths over, under, or around obstacles. It can jump up one block and jump down three blocks, but if it cannot find a path to the destination it will just teleport.

### maxPathRadius
This applies only to the "AStar" pathfinding, and it limits the algorithm such that it only searches for a path in the nearby area. If this value is set to too large, you may risk crashing your server from loading too many chunks or stack overflow. Recommended values is around 30~100.

### nonSolid
These are extra blocks that should also be considered non-solid, for the purposes of pathfinding. Most blocks are already taken care of by the built-in isSolid function, but some are not, and this is where you would put them. I will also update these as necessary.