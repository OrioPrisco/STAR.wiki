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
"background color r": "0x000000000000FF2F",
"background color g": "0x000000000000FF2F",
"background color b": "0x0000000000000000",
```

## Room file

A file with the `.roo` extension. Contains rooms for the game to generate  
Can be edited using [Advanced Geomancy](https://snakeblock.itch.io/advanced-geomancy)


## Boolean

a True or false value.
0 = false, 1 = true  

## Sprite

Sprite names start with `spr_`. You can use something like [Undertale Mod Tool](https://github.com/UnderminersTeam/UndertaleModTool) to extract all the sprites.  
While you technically can repace wny sprite wit hany other, if the sprite does not have enough animation frames the game will crash when trying to display the missing animation frame.  
`spr_kleines` is a nice one to use, it has 7 animations frames, and who doesn't love kleines.  
