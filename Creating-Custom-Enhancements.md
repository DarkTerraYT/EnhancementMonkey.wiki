# Requirements
Some sort of IDE (I use Microsoft Visual Studio as it's a great one and it's free but any works)
BTD6 Mod Helper & BTD6 Modding Knowledge, if you don't know how to create mods you can look at [The BTD Mod Helper Wiki](https://gurrenm3.github.io/BTD-Mod-Helper/wiki/Home) or [my series on modding BTD6](https://www.youtube.com/watch?v=G09bGRxPaNg&list=PLHtIkqHim9TS6d2e7ECxGOoEaCXWZQCGS).

## Adding Enhancement Monkey and other mods as refrences

First you're going to need to add Enhancement Monkey as a reference in your project. The easiest and quickest way is to add this to your csproj (UNDER where you import `btd6.targets`)
```xml
	<ItemGroup>
		<Reference Include="EnhancementMonkey">
			<HintPath>$(BloonsTD6)\Mods\EnhancementMonkey.dll</HintPath>
		</Reference>
	</ItemGroup>
```

If you're adding content from a mod that is optional, then add this to your `BloonsTD6Mod` file above the namespace. 
```csharp
[assembly: MelonOptionalDependencies("ModDllName1", "ModDllName2"...)]
``` 

If you do add any optional dependencies, make sure to override `ModID` in your enhancement and set it to the mod's ID. Please know you cannot set EnhancementMonkey as the ModID to stop it from loading if EnhancementMonkey isn't present.

<details>
<summary>Getting Mod IDs</summary>

All you need to do is put this code into your BloonsTD6Mod class.

```csharp
    public override void OnTitleScreen()
    {
        foreach(var bloonsMod in ModHelper.Mods) 
        {
            ModHelper.Msg<Mod>(bloonsMod.IDPrefix);
        }
    }
```

</details>

<details>
<summary>Optional Dependency Example</summary>

```csharp
using MelonLoader;
using BTD_Mod_Helper;
using ModNamespace;

[assembly: MelonInfo(typeof(ModNamespace.Mod), ModHelperData.Name, ModHelperData.Version, ModHelperData.RepoOwner)]
[assembly: MelonGame("Ninja Kiwi", "BloonsTD6")]
[assembly: MelonOptionalDependencies("CardMonkey")]

namespace ModNamespace;

public class Mod : BloonsTD6Mod
{
    public override void OnApplicationStart()
    {
        ModHelper.Log<Mod>("Mod Loaded!");
    }
}

internal class Card : ModEnhancement
{
    public override string Icon => GetSpriteReference<CardMonkeyMod>("CutTheDeck-Icon").GUID;

    public override string? ModID => "CardMonkey"; // ModID here prevents this enhancement from loading if Card Monkey is not present.

    public override int BaseCost => 210;

    public override EnhancementType EnhancementGroup => EnhancementType.Weapon;

    public override ModifyType Modifies => ModifyType.Tower;

    protected override void ModifyTower(TowerModel towerModel)
    {
        AttackModel atck = GetTowerModel<CardMonkey.CardMonkey>().GetAttackModel();
        atck.range = towerModel.range;

        towerModel.AddBehavior(atck);
    }
}

```

</details>

Be sure to add `public const string Dependencies = "DarkTerraYT/EnhancementMonkey";` to your `ModHelperData` Class.

<details>
<summary>ModHelperData Example</summary>

```csharp
public static class ModHelperData
{
    public const string WorksOnVersion = "43.0";
    public const string Version = "1.0.0";
    public const string Name = "ModName";

    public const string Description = "An empty mod.";

    public const string RepoOwner = ""; // TODO add your github username hero, also in the download url in README.md
    public const string RepoName = ""; // TODO add your repo name here, also in the download url in README.md

    public const string Dependencies = "DarkTerraYT/EnhancementMonkey"; // Lets Mod Helper know that your mod requires EnhancementMonkey
}
```

</details>

## Creating an Enhancement

***In this example I'm adding enhancement monkey support to Dark's Towers, though this will come out when I finish most of enhancement monkey.***

First create a new class, call it whatever you like. I'm calling it PlasmaDarts.

You want to use extend the base class ModEnhancement for this.
Example:
```csharp
    internal class PlasmaDarts : ModEnhancement
    {
        public override string Icon => throw new NotImplementedException();

        public override int BaseCost => throw new NotImplementedException();

        public override EnhancementType EnhancementGroup => throw new NotImplementedException();

        public override ModifyType Modifies => throw new NotImplementedException();
    }
```

There are several things you'll need to do here. 

First set `string Icon` to a sprite reference GUID. If you're using a vanilla sprite get it from the class VanillaSprites, otherwise use GetTextureGUID<Mod>(TextureName).

Set `int BaseCost` to the base cost of your enhancement. Please note that this price stays the same across all game modes. (May change later). The enhancement level will automatically be set from your cost. If you do not want this override and set `AutoEnhancementLevel` to `false` and override and set `NewEnhancementLevel` to an `ModEnhancement.EnhancementLevel` enum value.

`Enhancement Type EnhancementGroup` sets which submenu to put it in. Since I'm adding plasma darts, I'm setting this to EnhancementType.Weapon.

`ModifyType Modifies` changes what this modifies. Set this to `ModifyType.Tower` since we're only adding a weapon. Learn what the modify types do [here!](https://github.com/DarkTerraYT/EnhancementMonkey/wiki/Docs#modify-type)

**NOTE:** `EnhancementType.Normal` is the stat menu!

Next I'll be adding `ModifyTower(TowerModel)` to add the 0-0-0 Plasma monkey attack model to the tower. `ModifyTower` is only ran if `Modifies` is set to atleast `ModifyType.Tower`.
If you have `Modifies` set to `ModifyType.Weapon` or `ModifyType.WeaponAndProjectile` then add `ModifyWeapon(WeaponModel).`
If you have `Modifies` set to `ModifyType.Projectile` or `ModifyType.WeaponAndProjectile` then add `ModifyProjectile(ProjectileModel)`.

<details>
<summary>Full example</summary>

```csharp
    public class PlasmaDarts : ModEnhancement
    {
        public override string Icon => GetTextureGUID<DarksTowersClass>("PlasmaDart");

        public override int BaseCost => 2850;

        public override EnhancementType EnhancementGroup => EnhancementType.Weapon;

        public override ModifyType Modifies => ModifyType.Tower;

        protected override void ModifyTower(TowerModel towerModel)
        {
            var attack = GetTowerModel<PlasmaMonkey>().GetAttackModel().Duplicate();

            attack = Apply(attack);

            towerModel.AddBehavior(attack);
        }
    }
```

</details>