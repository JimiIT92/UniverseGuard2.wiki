# **/rg flag** #

Set a flag value for the current editing Region

### COMMAND SYNTAX ###
`/rg flag <subflag> <flag> <value>`

### COMMAND USAGE ###
While editing a Region you can set a flag value for it. This will affect how players, entities and the world interact with your Region. 99% of the time you will run this command, so it's very important that you understand how to use it. Let's see what the parameters are and what they do:
* **_subflag_**
The subflag parameter is used to determine wich type of flag you are setting. There are different types of subflags
1. **flag**: this indicates a simple flag value. You can see the list of flags in the [Flag page](https://github.com/JimiIT92/UniverseGuard2/wiki/Flags)
2. **interact**: this will let you specify if players can or cannot interact with a block  inside the Region. You can see the list of valid interactable blocks in the [Flag page](https://github.com/JimiIT92/UniverseGuard2/wiki/Flags)
3. **vehicleplace**: this will let you specify if players can place a specific vehicle inside the Region. You can see the list of valid vehicles in the [Flag page](https://github.com/JimiIT92/UniverseGuard2/wiki/Flags)
4. **vehicledestroy**: this will let you specify if players can place a specific vehicle inside the Region. You can see the list of valid vehicles in the [Flag page](https://github.com/JimiIT92/UniverseGuard2/wiki/Flags)
5. **explosiondamage**: this will let you specify if an explosion can damage entities inside the Region. You can see the list of valid explosions in the [Flag page](https://github.com/JimiIT92/UniverseGuard2/wiki/Flags)
6. **explosiondestroy**: this will let you specify if an explosion can destroy blocks inside the Region. You can see the list of valid explosions in the [Flag page](https://github.com/JimiIT92/UniverseGuard2/wiki/Flags)
7. **mobspawn**: this will let you specify if a mob can spawn inside the Region. You can see how to specify a mob in the [Flag page](https://github.com/JimiIT92/UniverseGuard2/wiki/Flags)
8. **mobdamage**: this will let you specify if a mob can damage players inside the Region. You can see how to specify a mob in the [Flag page](https://github.com/JimiIT92/UniverseGuard2/wiki/Flags)
9. **mobpve**: this will let you specify if player can damage a mob inside the Region. You can see how to specify a mob in the [Flag page](https://github.com/JimiIT92/UniverseGuard2/wiki/Flags)
10. **mobdrop**: this will let you specify if a mob can drop items on death inside the Region. You can see how to specify a mob in the [Flag page](https://github.com/JimiIT92/UniverseGuard2/wiki/Flags)
* **_flag_**
The flag parameter is used to determine wich type of flag you are setting. You can see the list of valid flags in the [Flag page](https://github.com/JimiIT92/UniverseGuard2/wiki/Flags)
* **_value_**
The value parameter is used to determine if a flag is enabled or disabled. Type true if you want to enable a flag, false otherwise. You can see what a flag does when is enabled or disabled by looking the specific [Flag page](https://github.com/JimiIT92/UniverseGuard2/wiki/Flags). You can see the list of valid flags in the [Flag page](https://github.com/JimiIT92/UniverseGuard2/wiki/Flags)

### PERMISSION ###
You must have the **ALL** permission to run this command

### COMMAND ALIASES ###
This command can be also run with
`/region flag`