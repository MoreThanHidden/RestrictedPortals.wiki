## Blocking access to the overworld
Just need to add the Overworld to the Dimension config.

### Screenshots of example config:

![image](https://user-images.githubusercontent.com/1351964/90329453-96409900-dfd7-11ea-9c37-d40b42d5aa10.png)
![image](https://user-images.githubusercontent.com/1351964/90329479-d3a52680-dfd7-11ea-87cd-27543593ef8f.png)

### Example config:
```toml
[options]
	#Message that displays when Teleport is blocked
	blockedmessage = "Please obtain a %item% to enter the %dim%"
	#Prevents Death by Teleporting Player to Spawn if trying to enter an Ender Portal
	preventdeath = true
	#Description for the Advancements
	description = "Obtain a %item%"
	#Comma seperated list of Dimension Resource Names
	dimresname = "minecraft:the_nether,minecraft:the_end,minecraft:overworld"
	#Title for the Advancements
	craftedmessage = "%dim% Unlocked!"
	#Comma seperated list of items that when crafted unlock the corresponding dimension
	craftitems = "minecraft:flint_and_steel,minecraft:ender_eye,minecraft:grass_block"
	#Comma seperated list of Dimension Display Names
	dimnames = "Nether,End,Overworld"

```