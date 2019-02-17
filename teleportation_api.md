# Teleportation API
This module lets you teleport entity to some location using scoreboard.  

## How to use
1. tell the API where to teleport to, simply set the score of your desired location.  
   `scoreboard players set #bb.tp_api.input.target.x bb.variable <target X>`  
   `scoreboard players set #bb.tp_api.input.target.y bb.variable <target Y>`  
   `scoreboard players set #bb.tp_api.input.target.z bb.variable <target Z>`  
2. run `/execute as <target entity> at @s run function boomber:teleportation_api/tp`

# Advanced Teleporting

## Custom Location Teleporting
Instead of using your target's position, it'll use whatever position you told it to do.  
1). Enabled custom location mode [ `scoreboard players set #bb.tp_api.cpos bb.variable 1` ] (you have to run this everytime you want custom location teleporting because it'll be set back to 0 everytime it teleported something)  
2). Set custom location  
 [ `scoreboard players set #bb.tp_api.input.pos.x bb.variable <x>`  ]  
 [ `scoreboard players set #bb.tp_api.input.pos.y bb.variable <y>`  ]  
 [ `scoreboard players set #bb.tp_api.input.pos.z bb.variable <z>`  ]  
3). run tp function [ `execute as <target> at @s run function boomber:teleportation_api/tp` ]  

### How it works
As you already know with custom location teleporting it'll use your given position instead of target's position but what actually is the difference?  

Let's say we have target called "[A]" at (145x + 80y + 145z) and we tp [A] to (250x + 80y + 250z), [A] will arrived at that location as expected.  
Now let's do this with custom location, [A] is at (145x + 80y + 145z) and custom location is (150x + 80y + 150z) then we tp [A] to (250x + 80y + 250z) this time [A] arrived at (245x + 80y + 245z) because [A] is at ((-5x) + 0y + (-5z)) offset from where the custom location is.  

To put it simply, the custom location will take the offset of a target into account. It could be useful when you want to teleport multiple entities to one location while maintaining their relative location of each other.