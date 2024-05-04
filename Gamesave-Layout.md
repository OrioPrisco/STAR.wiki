This file covers what Variables inside of the the gamesave.d13 savefile do.

Many values are not yet known, It is not recommended you modify those as the effects are uknown and can modify your permanent savedata, It has happened before.  
Especially do not mess with the first few lines, those DEFINITELY affect your permanent savedata.  
It is HIGHLY recommended you backup your savedata and that you do not load gamesaves from previous runs or other people.  

# The Schema of the Database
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

## Max Multiplier

The maximum the multiplier can reach.  
If lower than your multiplier, you will slowly lose multiplier as you scrap fools.  

## Bomb charges

The amount of bombs you have, divided by 3.  
You need to complete 3 rooms to gain a bomb, so 1 represents 1/3 of a bomb.  

## Max bomb charges

The maximum amount of bombs you can replenish, also divided by 3.  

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

## Quickening revive

A [Boolean](Data-types#boolean)  
Whether you can still be revived by quickening.  
You do not need the quickening upgrade for this to function.  

## Key

A [Boolean](Data-types#boolean)  
Whether you kep the key from the last floor to salvage it, or not.  

## Scrap Runner meter

How full the scrap runner meter is.  
2000 is a full bar, higher gives you more time before it depletes.  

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

## Beat Bloke

A [Boolean](Data-types#boolean)  
Setting this to 1 will give Bloke the alternate sprite with bandages on their head.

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
The cartridge `err_integer_overflow` is actually what controls being able to reach database and loop. The reason for this value's existance escapes us all.  

## Current Loop

The current loop number.  
If not zero it will be displayed on the info screen.  
If not zero the cartridge `err_integer_overflow` is not required to loop.  

## Chaos Mode

A [Boolean](Data-types#boolean)  
If true enables chaos ship's random weapon mode.  
Does not prevent weapons from spawning (Although picking them up will just be an ammo refill as it will immediatly get randomized).  

## Sword Mode

A [Boolean](Data-types#boolean)  
If true makes all weapons that appears swords, as if you were playing overlord.  

## No Normal weapons

A [Boolean](Data-types#boolean)  
If true makes normal weapons not spawn.  
This is used for skully and chaos ship.  

## No Bombs

A [Boolean](Data-types#boolean)  
If true disables Bombs.  
There is still a way to make bombs appear but they will be scrapped for debris.  

## Skully Mode

A [Boolean](Data-types#boolean)  
If True generated weapons will be skully type weapons.  
Also changes the rewards obtained from defeating a boss.  
If [No normal weapons](#no-normal-weapons) is not true, then regular weapons will appear in shops/secret rooms, and will act weirdly.  

## Basic weapon

A [Boolean](Data-types#boolean)  
If true:
* ammo will be consumed, and when it reaches 0 you will go back to the peashooter.  
* ammo is displayed as the infinity symbol
* the character portrait is shown instead of the weapon type
* the weapon cannot be blessed
* crates cannot be opened
...  

In general, it acts like a peashooter.  

If set to true, the weapon field will modify your peashooter, However switching to a weapon and back to peashooter resets it.  

Note that the peashooter doesn't use all fields, The weapon exclusive fields have odd values when using the peashooter. If you desire to make your own weapon, do not forget to use sane values for those fields.  

## Weapon

An [enum](Data-types#enum)  
The type of the projectile you shoot.  
Affects the peashooter.  

## Weapon name

The name of the weapon you wield.  
Sadly this field is useless, you cannot change the name of your weapon.  

## Weapon Damage

The damage dealt by your weapon.  
Applies to the peashooter as well.  

## Ammo divisor

The amount of ammo consumed by shooting your weapon.  
A value of 1 will give you 500 shots at 100% ammo multiplier.  
The peashooter doesn't use this field, and it's default value is 0, which you can leave as is, but it will give you infinite ammo and have some odd interactions, notably with crates.  

## Laser duration

Controls how long the laser weapon lasts.  
The total damage stays roughly the same, but it is evenly distributed along the entire duration.  
The default value id 20.  

## Projectile Speed

The speed of the projectiles you shoot.  
Applies to the peashooter as well.  

## Firerate

The amount of frames you need to wait to shoot again.  
Applies to the peashooter as well.  

## Razors

The number of razors.  
Only works with the razor weapon.  

## Clip size

The amount of shots you can take before needing to reload when using the revolver.  

## Charge Clip size

The amount of shots you can take before needing to reload when using the charge weapon.  

## Blessing/curse

An [enum](Data-types#enum)  
Whether your weapon is blessed, cursed, or normal.  
Note that specific curses are keywords, and the curse only makes the weapon unequippable and break on it's own.  

## Keywords

A list of [enums](Data-types#enum)  
The keywords on your weapon.  
Curses are keywords.  
Some keywords are only meant for certain weapons and may not work properly on other weapons.  
You can have more than 4 keywords ! Go crazy !  

## Keyword count

The number of keywords on your weapon.  
Once it reaches 4, keyword stones can no longer add a keyword.  
However keyword stones cannot be fooled by setting this lower than the real count.  
If lower than the actual count, some keywords will not appear on the info screen, but they will still be active.  
If Higher than the actual count, the info screen will crash rendering a nonexistant keyword.  

## Available keywords

A list of [enums](Data-types#enum)  
The keywords you can obtain by using a keyword stone.  
If a keyword stone tries to present a choice and this list is empty, the game will crash !  

## Shield

A [Boolean](Data-types#boolean)  
Whether you have a shield or not.  

## Renegade Weapon deal active

A [Boolean](Data-types#boolean)  
If true the floor's starting room will spawn the gun stored in the renegade weapon fields.  

## Renegade Weapon starting room id ?

Changes the floor's starting room if [Renegade Weapon deal active](#renegade-weapon-deal-active) is true.  
`248` Is the normal starting room.  
You can use other values but results are very unstable and will probably crash.  

## Renegade Weapon fields

All the renegade weapon fields are the same as the regular weapon fields.  

## Jukebox music

The list of unlocked music in the jukebox.  

## Floors Data

See [Floor Layout](Floor-Layout)  
Note that nowhere lacks some fields present in other floors, andhas generally weird values.  

## Skully Weapon Data

See [Skully Weapon](Skully-Weapon)  
