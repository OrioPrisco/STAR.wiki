This file covers what Variables inside of the floor section of a savefile file do.  
  
Note that unlike other fields in the savefile, these fields are totally unchecked, because I, OrioPrisco, didn't bother doing it as of writing this.  
You can remove them or put a string instead of a number, and this tool will not complain whatsoever.  
The only thins done here is ocnverting colors from floating point numbers to a more bearable format, and back.  
The game however might be more picky with what it accepts, beware.  

# The Architecture of the Facility
-----------


## Background color

The [color](Data-types#color) of the background

## Object color 1 & 2

The [colors](Data-types#color) of certain elements like the upgrade troves  
Those items use 2 colors, typically the same colors but with slightly different shades  

## Previous, Next and index:
Previous refers to the previous floor to the one you're modifying. If Archives refer 4, that means the previous floor was Excavation. Changing this has no effect.  
Index refers to the current floor. Changing this has no effect.  
Next is self-explanatory! It changes where you're going next...  
*    tutorial = 2
*    hub = 3
*    excavation = 4
*    archives = 5
*    maintenance\_system = 6
*    bellows = 7
*    sanctum = 8
*    unknown = 9
*    the\_conduit = 10
*    temple = 11
*    nowhere = 12
*    d13\_battle = 13

## Name index

This controls the name that is displayed at the beginning of the floor  

*   'excavation' = 1
*   'archives' = 2
*   'maintenance system' = 3
*   'bellows' = 4
*   'sanctum' = 5
*   '???' = 6 (aka unknown)
*   'conduit' = 7 (nothing is displayed)
*   'temple' = 8
*   'nowhere' = 9


## Fragile  

Changes the appearance of breakable blocks  

## Prop

The [sprites](Data-types#sprite) to use for background props  

intended values are `spr_props[1-6/temple]` with 1 being excavations  

## Exhaust

The [sprites](Data-types#sprite) to use for exhaust block, also known as fire blocks.  
intended values are `spr_fireblock[1-6/temple]` with 1 being excavations  

## Decal up & down

The [sprites](Data-types#sprite) to use for decorations (candles, skulls, chains ...)  
intended values are `spr_decal_[up/down][1-4/temple]` with 1 being excavations  
sanctum and ??? use the same decorations as bellows.  

## Giant block

The [sprites](Data-types#sprite) to use for 3x3 blocks.  
intended values are `spr_giantblock[1-6/temple]` with 1 being excavations  

## Big  block

The [sprites](Data-types#sprite) to use for 2x2 blocks.  
intended values are `spr_bigblock[1-6/temple]` with 1 being excavations  

## Obstacle

The [sprites](Data-types#sprite) to use for tall accent blocks.  
intended values are `spr_obstacle[1-6/temple]` with 1 being excavations  

## Background

The [sprites](Data-types#sprite) to use for the background.  
intended values are `spr_bg_3[ /b-f/temple]` with no suffix (`spr_bg_3`) being excavations, and suffix `b` being archives  
The conduit uses `spr_nothing`, which is empty.  
Color is determined by the [Background color](#background-color)  

## Door

The [sprites](Data-types#sprite) to use for doors.  
intended values are `spr_lock[ /_2-_6/_temple]` with `spr_lock` being excavations and `spr_lock_2` being archives  

## Lantern

The [sprites](Data-types#sprite) to use for lanterns.  
intended values are `spr_lantern[ /_2-_6/_temple]` with `spr_lantern` being excavations and `spr_lantern_2` being archives  

## Floor

The [sprites](Data-types#sprite) to use for wall tiles.  
intended values are `spr_floor_[mask/b-e/temple]` with mask `being` excavations, and suffix 'b' being archives  
The conduit uses `spr_blackblock`, which is completely black.  

## Moveblock

A number controlling which sprites to use for the moving blocks.
Goes from 1 to 6, with 1 being excavation.

## Difficult  
Goes from 1.0 (Excavation difficulty) to 8.0 (Nowhere difficulty.). Can go Higher!  
-Changes floor size  
-Changes scrap dropped by enemies  
-Changes the cost in shops  
-Changes microcore difficulty  
-Changes temple tier  
-Changes the enemies difficulty in temple.  
-Changes the appearance of the pause screen.  

## Challenger
Changes the floor's Challenger.  
  
They are named in this way "obj\_NameOfTheChallenger"  
  
The names of the mini-bosses are actually put in the bestiary in small letters.  
if you want Autodoc to spawn in a floor, you can change that value to "obj\_autodoc"  
Pretty much anything can be use here, not just challengers, but most regular enemies will fail to open the doors once defeated  
  
THIS WILL NOT CHANGE WHO SHOWS UP IN THE SHOP.  
## Map:  
  
Refers to how a floor is generated.  
  
There are three possible map\_gen:  
  
* map\_gen\_normal  
* map\_gen\_conduit  
* map\_gen\_temple  
  
The names are self-explanatory.   
Due to the way the temple works, many of the properties (mostly sprites) are hardcoded for each branch, but the rooms not in a branch, like shops or the starting room, do use the properties in the floor data  
  
## Vault
 [Boolean](Data-types#boolean)
  
If set to true, there is a chance a Vault will spawn on the generated floor.  
## Weapon:  
[Boolean](Data-types#boolean)
  
If set to true, spawns a weapon on your floor guaranteed.   
Exception is made if you are using the chaos ship.  
## Special  
[Boolean](Data-types#boolean)
  
If set to true, spawns a special secret room on the floor.  
## Secret  
[Boolean](Data-types#boolean)
  
If set to true, spawns a secret room somewhere on the floor.  
## Upgrade  
[Boolean](Data-types#boolean)
  
If set to true, spawns an upgrade terminal on your floor guaranteed.  
## Shop  
[Boolean](Data-types#boolean)
  
If set to true, there is a chance a Shop will spawn on the generated floor.  
## Bosslist  
  
The list of bosses the floor is going to use to spawn the boss.  
Each list has the respective boss of a floor.   
Bosslist\_3 has Fish, Devourer, ArmorTac and Leviathan  for example.  
  
  
Goes from bosslist\_1 min to bosslist\_6 max.  
## Miniboss  
  
Path to a [Room File](Data-types#room-file). Miniboss rooms will be generated using that file.
  
ranges from "rooms/miniboss1.roo" to "rooms/miniboss6.roo"  

## Layout

Path to a [Room File](Data-type/#room-file). Regular rooms will be generated using that file.  
  
ranges from "rooms/rooms1.roo" to "rooms/rooms6.roo"  

## Danger Layout

Path to a [Room File](Data-type/#room-file). Danger rooms will be generated using that file.  
  
ranges from "rooms/danger/danger1.roo" to "rooms/danger/danger6.roo"  

## Music

Controls which music plays on the floor. Uses the names of the .ogg files in the game's folder, without the .ogg extension  
ex: `snd_blessing`

## Miniboss amount  

  
Changes the number of mini-bosses you have to beat in order to fight the Boss.  

Negative values act like 0.  
The game may fail to generate the required number of minibosses if the value is set too high.
  
