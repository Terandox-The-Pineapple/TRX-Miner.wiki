# Welcome to the TRX-Miner wiki!

Here you can get Information about the usage of my script.
If you miss something here, feel free to write a suggestion.


# Setup

## To use this script you will need:
* 1 turtle _(miner and crafter)_
* 2 chests or barrels
* 3 stacks torches
* 3 stacks coal or charcoal
* 1 Container of choice _(Can be modded and should be as big as possible)_

## To use the script:
1. Place the turtle against a wall _(Facing the direction it should dig)_
2. Place the container of choice behind the turtle
3. Fill the last 2 slots of the container with coal or charcoal _(Number of slots can be changed in the config)_
4. Fill the 2 slots in front of the coal or charcoal with torches _(Number of slots can be changed in the config)_
5. Fill the first slot of the turtle with torches _(at least 13 but 64 is better)_
6. Fill the second slot of the turtle with 2 chests or barrels
7. Fill the third slot of the turtle with 64 coal or charcoal
8. Run TRX-Miner \<n\> _(\<n\> is number of crossings it shouls dig)_
* instead of a using a number as \<n\>, you could also use true (turtle will dig until it has no fuel or torches left)
* The turtle will return to its storage container to restock torches and fuel after each crossing. _(Can be turned off in the config)_
* It will also store all of its mined ores inside the storage container. _(Can be turned off in the config)_
* The turtle will automaticly craft mined ores into block _(ores need to be whitelisted in the config)_

# Config

## Whitelists
**ores:** whitelist off all blocks the turtle should vein-mine and keep after mining.  
**compactable:** whitelist of all items the turtle should craft to blocks.  
**must\_keep:** whitelist of items the turtle should not trow away.  
**only\_vein\_mining:** whitelist of blocks the turtle should mine if 'only\_vein\_mining' option is enabled (replaces 'ores' whitelist)  
**area\_filler:** whitelist of blocks the turtle should keep a limited amount of for blocking of lava and water (only if 'replace\_lava' option is enabled)  
**replace\_lava:** whitelist of fluids the turtle should block off (only if 'replace\_lava' option is enabled)  
## Storage
**enabled:** If the storage container should be used or not (true if enabled | default = true)  
**coal\_slots:** How many slots in the storage container should be reserved for coal or charcoal (default = 2)  
**torch\_slots:** How many slots in the storage container should be reserved for torches (default = 2)  
## Vein\_Mining
**enabled:** If the turtle should vein-mine or not (true if enabled | default = true)  
**vein\_check\_limit:** Maximum amount of ores the turtle should mine in 1 ore-vein / ore-vein-cluster (default = 32)  
**do\_only\_vein\_mining:** If the turtle should only vein-mine and not dig tunnels (true if enabled | default = false)
## Mining
**strip2x2:** If turtle should make 2x2 strip-mining-tunnels (true if enabled | default = false)  
**tunnel\_spacing:** How many blocks space should be between the strip-mining-tunnels (default = 3)  
**funny\_chunk\_loading:** If the turtle should use the player as chunkloader (true if enabled | default = false | automaticly activates 'storage', 'replace\_lava' and 'do\_vein\_mining' options | player needs to stand on the right side of the storage container for this to work)  
## Replace\_Lava
**enabled:** If lava and water should be blocked off or not (true if enabled | default = false)  
**filler\_slots:** Number of 'area\_filler' block stacks the turtle should keep to block of lava and water (default = 2)  