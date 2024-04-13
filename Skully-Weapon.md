This file covers what the variables inside the skully weapon data does.  

# The blueprint of skully's weapon
-----------

## Splash

Influences the size of the aoe damage on bullet impact.  

## Pierce

The amount of enemies that your bullet can pass through.  

## Rune count

The amount of runes circling your ship.  
Doesn't need to be even.  
Fractional values result in an additional unaligned rune. 

## Damage Mod

Damage multiplier.  

## Homing

The strength of the homing ffect applied to your bullets.  

## Thunder cd

The frequency at which you shoot additional thunderhead shots.  

## Sprite

The [sprites](Data-types#sprite) to use for bullets.  
The size and shape of the sprite influences collision with enemies but not terrain.  

## Longload mod

Influences the speed at which you reload your weapon. Higher number means faster reload.  
Setting this to 0 make you unable to reload.  
Negative numbers make you reload instantly.  

## Sound

The sound that your weapon will make everytime you shoot.  

## Spread

Influences bullet spread.  
600 seems to be 360° spread.  

## Bullet

The object to shoot.  
Can be anything, but is also very prone to crashing.  

## Sword cd

Influences how often the sword swings.  
Requires the reflective keyword to work at all.  

## Proj count

The amount of projectiles shot each time you fire.  

## Bounce

The amount of times your bullet can bounce on walls.  

## Static

If non zero, shooting an enemy will create arc of electricity with a nearby enemy.  

## Velocity Mod

Influences the speed of your projectiles.  

## Reload mod

Influences fire rate. Higher number means faster fire rate.  
