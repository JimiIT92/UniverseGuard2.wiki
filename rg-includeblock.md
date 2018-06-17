# **/rg excludeblock** #
THIS COMMAND IS ONLY AVAILABLE IN 1.12.2 VERSION!

Reset a block from being handled by the place and/or destroy flag in the Region.

### COMMAND SYNTAX ###
`/rg includeblock <block> <type>`

### COMMAND USAGE ###
While editing a Region you can reset a block from being handled by the place and/or the destroy flag. This mean that the result of one or both those flags with that block will be restored. So, for example, if the place flag is set to false you won't be able to place that block, if is true you will. The block parameter must be in the form of : (for example minecraft:grass), the type parameter must be PLACE, DESTROY or BOTH, to specify from wich flag you want to exclude a block (BOTH means is excluded from both the place and the destroy flag)

### PERMISSION ###
You must have the **ALL** permission to run this command

### COMMAND ALIASES ###
This command can be also run with
`/region includeblock`