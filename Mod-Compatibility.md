## Custom Rings
In the Supernova Mod we have an custom item type called a ring.
A mod can make its own rings using [**Weak**](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content#weak-references-aka-weakreferences-expert) or [**Strong**](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content#strong-references-aka-modreferences-expert) References.

#### Setup
To reference the Supernova Mod we must first edit the [build.txt](https://github.com/tModLoader/tModLoader/wiki/build.txt) file.

##### For Weak reference
```txt
weakReferences = Supernova@0.1.5
```
Note: After the @ is the minimal version. Make sure this is 0.1.5 or above for the best experience.

##### For Strong reference
```txt
modReferences = Supernova
```
Note: Make sure the Supernova Mod is downloaded

<br>

#### Creating a Ring
In the Supernova Mod we use an abstract class to make a ring.
For more information on the abstract class go [here.](https://github.com/RickLugtigheid/SupernovaMod/wiki/RingBase-class)

Now to create a ring we create an new class like how we create an new mod item but instead of extending `ModItem` we extend `RingBase`.
Exmaple: 
```cs
using Terraria;
using Supernova; // So we can extend from RingBase

namespace YourMod.Your.Ring.Directory
{
	public class CustomRing : RingBase
	{
		public override void SetStaticDefaults()
		{
			// Set the item text defaults
			// Just like any item
			DisplayName.SetDefault("Custom Ring");
			Tooltip.SetDefault($"Does something when the 'Ring Ability button' is pressed. {RingBase.RING_HELP}");
		}
		public override void SetDefaults()
		{
			// Set the item defaults
			// Just like any item
			item.width = 16;
			item.height = 16;
			item.maxStack = 1;
			item.value = Item.buyPrice(0, 5, 0, 0);
		}

		/// [Optional] = false
		/// <summary>
		/// The amount of milliseconds to wait before we can use the ring again
		/// </summary>
		public override int cooldown => 1350;

		/// [Optional] = false
		public override void OnRingActivate(Player player)
		{
			// Code to run when this ring is in the ring slot and the ability button 'Q' is pressed
		}

		/// [Optional] = true
		public override bool RingCanActivate()
		{
			// Here you can do checks for if the ring can be used
			// DEFAULT = true

			// For example lets say we can only use the ring when on fire
			// Note: Main.player[0] doesn't have to be the curent player
			return Main.player[0].HasBuff(Terraria.ID.BuffID.OnFire);
		}

		/// [Optional] = true
		public override void OnRingCooldown(int curentCooldown, Player player)
		{
			// Runs every milliseconds when the ring is in the ring slot and cooling down
		}
	}
}
```
Note: Dont worry when you have lots of errors.
This is because syntax is not loaded by your IDE.
