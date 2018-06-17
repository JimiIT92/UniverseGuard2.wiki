Flags are used to determine the Region behavior. All players who have permissions or are members of a Region will bypass most of this flags (when they refers to a player activity). Here below is a list of all the current available flags. You can see the list of all flags and their use by using [/rg help](https://github.com/JimiIT92/UniverseGuard2/wiki/rg-help) command

***
### SIMPLE FLAGS ###
You can set simple flags in your Region by using the **`/rg flag flag`** command. There you can set one of these:

**[place](https://github.com/JimiIT92/UniverseGuard2/wiki/place)**

**[destroy](https://github.com/JimiIT92/UniverseGuard2/wiki/destroy)**

**[pvp](https://github.com/JimiIT92/UniverseGuard2/wiki/pvp)**

**[expdrop](https://github.com/JimiIT92/UniverseGuard2/wiki/expdrop)**

**[itemdrop](https://github.com/JimiIT92/UniverseGuard2/wiki/itemdrop)**

**[itempickup](https://github.com/JimiIT92/UniverseGuard2/wiki/itempickup)**

**[enderpearl](https://github.com/JimiIT92/UniverseGuard2/wiki/enderpearl)**

**[sleep](https://github.com/JimiIT92/UniverseGuard2/wiki/sleep)**

**[lighter](https://github.com/JimiIT92/UniverseGuard2/wiki/lighter)**

**[chests](https://github.com/JimiIT92/UniverseGuard2/wiki/chests)**

**[trappedchests](https://github.com/JimiIT92/UniverseGuard2/wiki/trappedchests)**

**[waterflow](https://github.com/JimiIT92/UniverseGuard2/wiki/waterflow)**

**[lavaflow](https://github.com/JimiIT92/UniverseGuard2/wiki/lavaflow)**

**[otherliquidsflow](https://github.com/JimiIT92/UniverseGuard2/wiki/otherliquidsflow)**

**[leafdecay](https://github.com/JimiIT92/UniverseGuard2/wiki/leafdecay)**

**[firespread](https://github.com/JimiIT92/UniverseGuard2/wiki/firespread)**

**[potionsplash](https://github.com/JimiIT92/UniverseGuard2/wiki/potionsplash)**

**[falldamage](https://github.com/JimiIT92/UniverseGuard2/wiki/falldamage)**

**[cantp](https://github.com/JimiIT92/UniverseGuard2/wiki/cantp)**

**[canspawn](https://github.com/JimiIT92/UniverseGuard2/wiki/canspawn)**

**[hunger](https://github.com/JimiIT92/UniverseGuard2/wiki/hunger)**

**[enderchests](https://github.com/JimiIT92/UniverseGuard2/wiki/enderchests)**

**[walldamage](https://github.com/JimiIT92/UniverseGuard2/wiki/walldamage)**

**[drown](https://github.com/JimiIT92/UniverseGuard2/wiki/drown)**

**[invincible](https://github.com/JimiIT92/UniverseGuard2/wiki/invincible)**

**[cactusdamage](https://github.com/JimiIT92/UniverseGuard2/wiki/cactusdamage)**

**[firedamage](https://github.com/JimiIT92/UniverseGuard2/wiki/firedamage)**

**[endermangrief](https://github.com/JimiIT92/UniverseGuard2/wiki/endermangrief)**

**[enderdragonblockdamage](https://github.com/JimiIT92/UniverseGuard2/wiki/enderdragonblockdamage)**

**[hidelocation](https://github.com/JimiIT92/UniverseGuard2/wiki/hidelocation)**

**[hideflags](https://github.com/JimiIT92/UniverseGuard2/wiki/hideflags)**

**[hidemembers](https://github.com/JimiIT92/UniverseGuard2/wiki/hidemembers)**

**[hideregion](https://github.com/JimiIT92/UniverseGuard2/wiki/hideregion)**

**[sendchat](https://github.com/JimiIT92/UniverseGuard2/wiki/sendchat)**

**[icemelt](https://github.com/JimiIT92/UniverseGuard2/wiki/icemelt)**

**[vinesgrowth](https://github.com/JimiIT92/UniverseGuard2/wiki/vinesgrowth)**

**[enter](https://github.com/JimiIT92/UniverseGuard2/wiki/enter)**

**[exit](https://github.com/JimiIT92/UniverseGuard2/wiki/exit)**

**[trample](https://github.com/JimiIT92/UniverseGuard2/wiki/trample)**

**[pistons (1.12.2 only)](https://github.com/JimiIT92/UniverseGuard2/wiki/pistons)**

**[shulkerboxes (1.12.2 only)](https://github.com/JimiIT92/UniverseGuard2/wiki/shulkerboxes)**

**[frostwalker(1.12.2 only)](https://github.com/JimiIT92/UniverseGuard2/wiki/frostwalker)**

**[fishingpole(1.12.2 only)](https://github.com/JimiIT92/UniverseGuard2/wiki/fishingpole)**

### NON-SIMPLE FLAGS SPECIAL CASES ###
Non-simple flags can be set using some special keywords specific for them. Those keywords are:
* **all**: if set to true it will enable everything related to that flag (for example, set this to true to interacts will enable all interacts), else will disable everything related to that flag (for example, set this to false to interacts will disable all interacts). Except for mobs-flags this will override any previous value (for example, if painting interact was set to true and you set this to false, painting interact will be set to false too)
* **allhostile**: this applies only to mob flags. If set to true will enable every mob flag related to hostile mobs, else it will disable
* **allpassive**: this applies only to mob flags. If set to true will enable every mob flag related to neutral and peaceful mobs, else it will disable

### INTERACTS FLAGS ###
You can allow or disable an interaction with some blocks in your Region by using the **`/rg flag interact`** command. There you can set one of these:

**[craftingtable](https://github.com/JimiIT92/UniverseGuard2/wiki/craftingtable)**

**[enchantingtable](https://github.com/JimiIT92/UniverseGuard2/wiki/enchantingtable)**

**[itemframe](https://github.com/JimiIT92/UniverseGuard2/wiki/itemframe)**

**[armorstand](https://github.com/JimiIT92/UniverseGuard2/wiki/armorstand)**

**[anvil](https://github.com/JimiIT92/UniverseGuard2/wiki/anvil)**

**[hopper](https://github.com/JimiIT92/UniverseGuard2/wiki/hopper)**

**[lever](https://github.com/JimiIT92/UniverseGuard2/wiki/lever)**

**[button](https://github.com/JimiIT92/UniverseGuard2/wiki/button)**

**[furnace](https://github.com/JimiIT92/UniverseGuard2/wiki/furnace)**

**[door](https://github.com/JimiIT92/UniverseGuard2/wiki/door)**

**[sign](https://github.com/JimiIT92/UniverseGuard2/wiki/sign)**

**[fencegate](https://github.com/JimiIT92/UniverseGuard2/wiki/fencegate)**

**[trapdoor](https://github.com/JimiIT92/UniverseGuard2/wiki/trapdoor)**

### VEHICLE FLAGS ###
You can allow or disable placing a vehicle in your Region by using the **`/rg flag vehicleplace`** command. 

You can also allow or disable breaking a vehicle in your Region by using the **`/rg flag vehicledestroy`** command. 

There you can set one of these:

**[minecart](https://github.com/JimiIT92/UniverseGuard2/wiki/minecart)**

**[boat](https://github.com/JimiIT92/UniverseGuard2/wiki/boat)**

### EXPLOSIONS FLAGS ###

You can let or deny explosions make damage to entities in your Region by using the **`/rg flag explosiondamage`** command. 

You can also let or deny explosions breaking blocks in your Region by using the **`/rg flag explosiondestroy`** command. 

There you can set one of these:

**[tnt](https://github.com/JimiIT92/UniverseGuard2/wiki/tnt)**

**[creeper](https://github.com/JimiIT92/UniverseGuard2/wiki/creeper)**

**[endercrystal](https://github.com/JimiIT92/UniverseGuard2/wiki/endercrystal)**

**[fireball](https://github.com/JimiIT92/UniverseGuard2/wiki/fireball)**

**[enderdragon](https://github.com/JimiIT92/UniverseGuard2/wiki/enderdragon)**

### MOB FLAGS ###

You can allow or disable a mob spawning in your Region by using the **`/rg flag mobspawn`** command. 

You can allow or disable a players making damage to a mob in your Region by using the **`/rg flag mobpve`** command. 

You can allow or disable a mob dealing damage to players in your Region by using the **`/rg flag mobdamage`** command. 

You can allow or disable a mob drop items on death in your Region by using the **`/rg flag mobdrop`** command. 

You can allow or disable a mob interaction in your Region by using the **`/rg flag mobinteract`** command. 

There isn't a list to choose from in this case, you can specify whatever entity you want. To specify a mob just type it's name or it's id. This has been done so non-vanilla entities can be handled as well.
