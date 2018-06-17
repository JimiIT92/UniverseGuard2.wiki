# **/rg excludeblock** #
THIS COMMAND IS ONLY AVAILABLE IN 1.12.2 VERSION!

Exclude a block from being handled by the place and/or destroy flag in the Region.

### COMMAND SYNTAX ###
`/rg excludeblock <block> <type>`

### COMMAND USAGE ###
While editing a Region you can exclude a block from being handled by the place and/or the destroy flag. This mean that, for example, if the place flag is set to false you'll still be able to place an excluded block, if is set to true you won't. Same for the destroy flag. The block parameter must be in the form of <modid>:<block> (for example minecraft:grass), the type parameter must be PLACE, DESTROY or BOTH, to specify from wich flag you want to exclude a block (BOTH means is excluded from both the place and the destroy flag)

### PERMISSION ###
You must have the **ALL** permission to run this command

### COMMAND ALIASES ###
This command can be also run with
`/region excludeblock`