# **/rg add** #

Add a member to the current editing Region

### COMMAND SYNTAX ###
`/rg add <role> <player> [region]`

### COMMAND USAGE ###

You can add some members to a Region. By doing this, these players will have all permissions inside that Region.
Paremeters:
* **_role_**: Specify wich role a player will have in the Region. Currently this has no effect but a gerarchic system for the region members will be implemented soon. You can see the list of availables roles in the [Region Role](https://github.com/JimiIT92/UniverseGuard2/wiki/Roles) page.
* **_player_**: Specify the player to add to the Region
* **_region_**: Optional parameter. If you are not editing a Region you can still run this command by specifyng wich Region the player will be added

By default you can add a player as a member of only one Region. However you can set the property **unique_regions** in the config file to false to allow players be members of more Regions

### PERMISSION ###
You must have the **REGION** permission to run this command

### COMMAND ALIASES ###
This command can be also run with
`/region add`