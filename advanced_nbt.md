# Advanced NBT 
This module is all about manipulating nbt.
## Memory
This module required entity <@e[tag=boomber.utils.memory]> to operate, this entity should already be handled by Boomber's Utility itself so all you need to do is referring to this entity when it's required but if somehow the entity is gone from the world calling [ /function boomber:utils/reset_memory ] will respawn the entity but keep in mind that anything data that you store inside will be removed.

## Input
This can be anything that you need this module to do, Each function will specify what to put in this field. 
Location: <@e[tag=boomber.utils.memory]> ArmorItems[3].tag.ucit.boomber.nbt.input

## Output
Pretty self-explanatory...
Location: <@e[tag=boomber.utils.memory]> ArmorItems[3].tag.ucit.boomber.nbt.output