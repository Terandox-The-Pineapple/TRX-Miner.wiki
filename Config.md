# 1. Whitelists
* Normal entys like `minecraft:stone` are meaning the block/item id.
* Entrys starting with `#` are meaning tags.
* Entrys starting with `!` are meaning fluid source blocks.
* Entrys starting witn `+` are meaning other whitelists.
## ores:
whitelist off all blocks the turtle should vein-mine and keep after mining.  
## compactable:
whitelist of all items the turtle should craft to blocks.  
## must\_keep:
whitelist of items the turtle should not trow away.  
## only\_vein\_mining:
whitelist of blocks the turtle should mine if 'only\_vein\_mining' option is enabled (replaces 'ores' whitelist)  
## area\_filler:
whitelist of blocks the turtle should keep a limited amount of for blocking of lava and water (only if 'replace\_lava' option is enabled)  
## replace\_lava:
whitelist of fluids the turtle should block off (only if 'replace\_lava' option is enabled)  
# 2. Storage
## enabled:
If the storage container should be used or not (true if enabled | default = true)  
## coal\_slots:
How many slots in the storage container should be reserved for coal or charcoal (default = 2)  
## torch\_slots:
How many slots in the storage container should be reserved for torches (default = 2)  
# 3. Vein\_Mining
## enabled:
If the turtle should vein-mine or not (true if enabled | default = true)  
## vein\_check\_limit:
Maximum amount of ores the turtle should mine in 1 ore-vein / ore-vein-cluster (default = 32)  
## do\_only\_vein\_mining:
If the turtle should only vein-mine and not dig tunnels (true if enabled | default = false)
# 4. Mining
## strip2x2:
If turtle should make 2x2 strip-mining-tunnels (true if enabled | default = false)  
## tunnel\_spacing:
How many blocks space should be between the strip-mining-tunnels (default = 3)  
## funny\_chunk\_loading:
If the turtle should use the player as chunkloader (true if enabled | default = false | automaticly activates 'storage', 'replace\_lava' and 'do\_vein\_mining' options | player needs to stand on the right side of the storage container for this to work)  
# 5. Replace\_Lava
## enabled:
If lava and water should be blocked off or not (true if enabled | default = false)  
## filler\_slots:
Number of 'area\_filler' block stacks the turtle should keep to block of lava and water (default = 2)  