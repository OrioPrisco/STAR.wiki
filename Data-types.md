This file covers the specifics of the data types used in the savefile.

# Data types
-----------


## Color

Technically stored as a double precision floating point number, but displayed as a hex number by the tool  
A color is stored as 3 numbers, the red blue and green channel.  
the format is   
0xGGGGGGGGGGCC3F  
  
where G denotes garbage, changing these will have no effect  
CC denotes the intensity of the channel in hexadecimal (base16). goes from 00 to FF  
3F the value 3F, if not present the channel will be considered as 00  
  
for example to make the backround a bright yellow (0xFFFF00)  
```
"background color r": "0x000000000000FF3F",
"background color g": "0x000000000000FF3F",
"background color b": "0x0000000000000000",
```

## Room file

A file with the `.roo` extension. Contains rooms for the game to generate  
Can be edited using [Advanced Geomancy](https://snakeblock.itch.io/advanced-geomancy)


## Boolean

a True or false value.
0 = false, 1 = true  

## Enum

Stored as a double precision floating point number but displayed as a string for convenience.  
A complete list of known values can be found in the file `enum.py`.  
  
Due to technical limitations, spaces cannot be used, they are replaced by underscores.  The name cannot start with a number.  
for example "13 leaf clover" is represented as `_13_leaf_clover`

## Sprite

Sprite names start with `spr_`. You can use something like [Undertale Mod Tool](https://github.com/UnderminersTeam/UndertaleModTool) to extract all the sprites.  
While you technically can repace wny sprite wit hany other, if the sprite does not have enough animation frames the game will crash when trying to display the missing animation frame.  
`spr_kleines` is a nice one to use, it has 7 animations frames, and who doesn't love kleines.  
  
For floor specific sprites, they are typically called `spr_SPRITENAME` and then a unique identifier, 1 through 6 for the regular floors, or temple for the temple. However the temple has many variations, hot cold wet pure(holy).  
the `spr_eatr` rooms use `spr_floor_spreatr` for the wall tiles, but otherwise reuse temple sprites  
ex:  `spr_giantblock1` for excavation, `spr_giantblock_temple` for normal temple, `spr_giantblock_temple_cold` for the icy path of the temple  
The conduit and ??? usually share the same sprites, with suffix 6, and nowhere does not have info for sprites, because each room as it's own theme  
