# To use this script you will need:
* 1 turtle _(miner and crafter)_
* 2 chests or barrels
* 3 stacks torches
* 3 stacks coal or charcoal
* 1 Container of choice _(Can be modded and should be as big as possible)_

# How to get the script
1. Open your turtles console
2. Run: `wget https://raw.githubusercontent.com/Terandox-The-Pineapple/TRX-Loader/main/TRX-Loader.lua TRX-Loader`
3. Run: `TRX-Loader`
4. Select 'Mining-System' and then 'Turtle'
5. After it finished the TRX-Miner-Interface should open.
6. Close it with 'Q'
7. Run `delete TRX-Loader`
8. TRX-Miner is now installed, you can open its interface by running `TRX-Miner`

# To use the script:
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