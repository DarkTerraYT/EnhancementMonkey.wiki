If you want to get straight to go to Creating Mod Enhancements

# Requirements
Some sort of IDE (I use Microsoft Visual Studio as it's a great one and it's free but any works (just use code editors))
A mod for BTD6 & BTD6 Modding Knowledge, if you don't know how to create mods you can look at [The BTD Mod Helper Wiki](https://gurrenm3.github.io/BTD-Mod-Helper/wiki/Home) or [my series on modding BTD6](https://www.youtube.com/watch?v=G09bGRxPaNg&list=PLHtIkqHim9TS6d2e7ECxGOoEaCXWZQCGS).

# `namespace EnhancementMonkey.Api.Enum`

## Enhancement Types
Enhancements have 5 used types.
1: Normal - Used
2: Weapon - Used
3: Ability - Used
4: Misc - Used
5: Hide - Unused 

![Enhancement Types](https://github.com/DarkTerraYT/EnhancementMonkey/blob/master/docs/EnhancementType.png)

Each of these enhancement types will put them in different submenus, if the enhancement type is hide it won't show up even if show hidden enhancements in on (unless someone creates a submenu for it xd). 

## Enhancement Level
There are 7 enhancement levels, this is to organize your enhancements and make them only accessible when you have the level unlocked.
0: Basic - Used
1: Good - Used
2: Great - Used
(the rest will be added when I make enhancements for them)
6: Hidden - Unused
if you use hidden it will be seen if Show Hidden Enhancements is turned on, unlike EnhancementType.Hide where you'll never be able to see it (unless someone creates a submenu for it xd)

## Modify Type
Modify type makes it so the enhancement will modify different things. There are currently 6 types.
-1: Unlock - Used -> Used only for enhancements that unlock other enhancements, if you set it to this it'll will load as long as it's level is unlocked
0: Other - Used -> Use to not run any of the other modify methods
1: Tower - Used -> Use to run ModifyTower (will run on any enhancement that is greater than other)
2: Weapon - Used -> Use to modify new weapons or if you want to modify certain projectiles
3: Projectile - Used -> Modify projectiles with damage models that are added
4: WeaponAndProjectile - Used -> Both Weapon and Projectile in one
### !if you have it so that it modifies new weapons or projectiles make sure you use ModifyProjectile/ModifyWeapon

# `namespace EnhancementMonkey.Api.Enhancements`
Has every enhancement from the base mod.

```cs
public abstract class ModEnhancement : ModContent
```