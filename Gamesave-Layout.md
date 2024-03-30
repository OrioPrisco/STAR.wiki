This file covers what Variables inside of the the gamesave.d13 savefile do.

Many values are not yet known, It is not recommended you modify those as the effects are uknown and can modify your permanent gamesave, It has happened before.  
Especially do no mess with the first few lines, those DEFINITELY affect your permanent save.  
It is HIGHLY recommended you backup your savedata and that you do not load gamesaves from previous runs or other people.  

# The Schema of the Databse
-----------

## Ship

An [enum](Data-types#enum)  
The ship you play as.  
Note that this is purely cosmetic, and does not affect gameplay.  

## Current HP

The amount of hp you have.  

## Max Hp

The maximum amount of hp you can have.  

## Hp parts

The amount of hp parts you have.  

## Scrap

The amount of debris you have.  

## Score

The Score.  

## Multiplier

The debris multiplier.  

## Bomb charges

The amount of bombs you have, divided by 3.  
You need to complete 3 rooms to gain a bomb, so 1 represents 1/3 of a bomb.  

## Bombs

A list of [enums](Data-types#enum)  
Represents the special bombs that you have.  
An empty list does not mean that you have no bombs, it means that all your bombs are normal bombs.  

## Upgrades

A list of [enums](Data-types#enum)  
Represents the upgrades that you have.  
Affects gameplay but not the visuals in the pause menu

## Upgrades (visual)

A list of [enums](Data-types#enum)  
Represents the upgrades that you have.  
Affects visuals in the pause menu but not gameplay.  

## Available Upgrades

A list of [enums](Data-types#enum)  
Represents the upgrades that can show up in an upgrade terminal.  

## Cartridges

A list of [enums](Data-types#enum)  
Represents the cartridges you own.  

## Cartridge count

The number of cartridges you own.  
Modifying this value seems to have no effect, but it will keep getting incremented when picking up new cartridges.  

## Available Cartridges

A list of [enums](Data-types#enum)  
Represents the cartridges that can show up during the run.  

## Blessing

An [enum](Data-types#enum)  
Represents the current Council's blessing.  

## Damage

The Damage multiplier.  
1.0 means 100%.  

## Ammo

The current amount of ammo.  
Goes from 0 to Max Ammo.  

## Max Ammo

The amount of max ammo.  
500 means 100%, it is the default max amount.  

## Active item

An [enum](Data-types#enum)  
Represents the current active item.  
Has no effect if `Active Items` is false.  

## Active item charges

The number of charges in the current active item.  
Has no effect if `Active Items` is false.  

## Active items

A [Boolean](Data-types#boolean)  
Determines whether active items are enabled or not.  
Enables Active items troves and items in shops.  
Enables using Active items and gaining charge from finishing rooms.  
Enables Opening shortcuts/secret rooms with item charges.  
Does not change available upgrades.  
Does not Disable bombs.  

## Time

The time spent this run in seconds.  

## Floor

An [enum](Data-types#enum)  
Represents the current floor.  

## Hardmode

A [Boolean](Data-types#boolean)  
Whether hardmode is enabled or not.  
Does not change The music in excavations.  

## Lethality

An [enum](Data-types#enum)  
Represents the run's lethality.  
Lethality is what determines whether collecting 4 hp parts gives you a max hp or a shield.  

## Times hit

The number of times you've been hit.  
Influences your rank on the result screen.  

## Rooms explored

The number of rooms you've explored.  
Influences your rank on the result screen.  

## Rooms total

The total number of rooms generated.  
Influences your rank on the result screen.  

## Secret explored

The number of secret rooms you've explored.  
Influences your rank on the result screen.  

## Secret total

The total number of secret rooms generated.  
Influences your rank on the result screen.  

## Loops

A [Boolean](Data-types#boolean)  
Whether loops are enabled or not.  

## Renegade Weapon deal active
TODO
