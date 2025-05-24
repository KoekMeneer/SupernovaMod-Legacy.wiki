# Mod Calls
For mod call documentation check the [wiki mod call page](https://terrariamods.wiki.gg/wiki/Supernova_Mod/Mod_Calls).
___

# Custom Rings
In the Supernova Mod we have an custom item type called a Ring, this documentation will show you how to make your own custom Ring.

## Before we start
Before we start we need to add a reference to the Supernova Mod so we can use the SupernovaRingItem class.
We can choose a [**Weak**](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content#weak-references-aka-weakreferences-expert) or [**Strong**](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content#strong-references-aka-modreferences-expert) Reference.

To reference the Supernova Mod we must first edit the [build.txt](https://github.com/tModLoader/tModLoader/wiki/build.txt) file.

##### For Weak reference
```txt
weakReferences = Supernova@0.1.9
```
**Note:** After the @ is the minimal version. Make sure this is 0.1.5 or above for the best experience.

##### For Strong reference
```txt
modReferences = Supernova
```
Note: Make sure the Supernova Mod is downloaded

## Example
```cs
using Terraria;
using SupernovaMod.Content.Items.Rings.BaseRings; // So we can extend from RingBase

namespace MyMod
{
    public class MyCustomRing : SupernovaRingItem
    {
        public override void SetDefaults()
        {
            base.SetDefaults(); // Sets the base defaults needed for a Ring item
            Item.width = 16;
            Item.height = 16;
        }

        // The ring use animation plays for 60 ticks / 1 second
        public override int MaxAnimationFrames => 60;

        // The base cooldown for this ring
        public override int BaseCooldown => 60 * 60; // 1 minute

        // The handles the ring activation
        public override void RingActivate(Player player, float ringPowerMulti)
        {
            // Do something here (like shoot a projectile or add a buff to the player)
        }

        // Runs every frame of the ring use animation
        public override void RingUseAnimation(Player player)
        {
            // For example the ProspectorsRing animation:
            //
            SoundEngine.PlaySound(SoundID.CoinPickup);

            Vector2 dustPos = player.Center + new Vector2(23, 0).RotatedByRandom(MathHelper.ToRadians(360));
            Vector2 diff = player.Center - dustPos;
            diff.Normalize();

            Dust.NewDustPerfect(dustPos, DustID.Gold, diff * 2).noGravity = true;
        }
    }
}
```
**Note:** Dont worry when you have lots of errors.
This is because syntax is not loaded by your IDE.