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

![WARNING](https://github.com/DarkTerraYT/EnhancementMonkey/blob/master/docs/WarningSignSmall.png)

If you have it so that it modifies new weapons or projectiles make sure you use ModifyProjectile/ModifyWeapon

# `namespace EnhancementMonkey.Api.Enhancements`
Has every enhancement from the base mod.

## `public abstract class ModEnhancement : ModContent`
ModEnhancement is the base class that every enhancement derives from. 

### Mod Enhancement Abstract Properties
Icon -> Icon to show in the enhancement's submenu
BaseCost -> How much it costs when it's first bought
EnhancementLevel -> Which level this enhancement is (see more [here](https://github.com/DarkTerraYT/EnhancementMonkey/wiki/Docs/#enhancement-level))
EnhancementGroup -> Which submenu to put it in
ModifyType -> What it modifies

### Mod Enhancement Optional Overrides 
All properties have default values

Description -> Description shown in the submenu

EnhancementName -> Name shown in the submenu

Background -> Enhancement Background shown in the submenu

Max -> Max amount of this enhancement that can be bought, if 0 unlimited can be bought

CostMultiplier -> How much more it costs after it's bought (+ BaseCost * CostMultiplier)

Priority -> Order in which it's loaded, if the same between multiple will use arbitrary ordering

LockedByDefault -> If locked by default, will not show up in the menu. Use if unlocked by another enhancement.

Methods:
ApplyEnhancement(Tower) -> Applies this enhancement to the given tower

Apply(AttackModel) -> Use this when adding new weapons. This will apply to every weapon model in the attack model

Apply(WeaponModel) -> Use this when adding new weapons. This will apply to this weapon model.

ModifyOther() -> Use to modify anything that isn't supplied by default

ModifyTower(Tower) -> Use to modify a Tower, to modify a tower model get it from the root model and duplicate it then update the root model to it when you're done

ModifyTower(TowerModel) -> Use to modify only a tower model. If you use this with ModifyTower(Tower) too, make sure to put `ModifyTower(towerModel);` in the it.

ModifyWeapon(WeaponModel) -> Use to modify new weapons when they're added, or to modify every projectile descendent.

ModifyProjectile(ProjectileModel) -> Use to modify new projectiles with a DamageMode.

OnLock -> Do stuff when the enhancement is locked

## `public abstract class WeaponEnhancement : ModEnhancement`
Makes it quicker to make enhancements that add weapons
Automatically sets ModifyType to Tower and EnhancementGroup to weapon.
### WeaponEnhancement Abstract Properties
All of [ModEnhancement](https://github.com/DarkTerraYT/EnhancementMonkey/wiki/Docs/#public-abstract-class-modenhancement--modcontent)'s abstract properties except for ModifyType and EnhancementGroup.
towerID -> which tower to take the attack model from

### WeaponEnhancement Optional Overrides
All of[ModEnhancement](https://github.com/DarkTerraYT/EnhancementMonkey/wiki/Docs/#public-abstract-class-modenhancement--modcontent)'s Optional Overrides
index -> index of the attack model

## `public abstract class ProgressionModEnhancement : ModEnhancement`
[ProgressionModEnhancement<T>](https://github.com/DarkTerraYT/EnhancementMonkey/wiki/Docs/#public-abstract-class-progressionmodenhancementt--progressionmodenhancement-where-t--modenhancement) without the generics.

### ProgressionModEnhancement Abstract Properties
EnhancementToUnlock - Which ModEnhancement to unlock when locked

## `public abstract class ProgressionModEnhancement<T> : ProgressionModEnhancement where T : ModEnhancement`
Makes it so that your enhancement unlocks another enhancement when it locks (make sure the enhancement you're unlocking has LockedByDefault set to true)

Set T to the ModEnhancement to unlock after this one is locked.