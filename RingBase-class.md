## RingBase:
* #### Properties
     * .RING_HELP: `const string`
     * .cooldown: `abstract int`
* #### Methods
     * [.OnRingActivate(Player player)](https://github.com/RickLugtigheid/SupernovaMod/wiki/RingBase-class#RingBaseOnRingActivate)
     * [.OnRingCooldown(int curentCooldown, Player player)](https://github.com/RickLugtigheid/SupernovaMod/wiki/RingBase-class#RingBaseOnRingCooldown)
     *  [.RingCanActivate(int curentCooldown, Player player)](https://github.com/RickLugtigheid/SupernovaMod/wiki/RingBase-class#RingBaseRingCanActivate)

---
<br>

## Properties:
#### RingBase.RING_HELP
```cs
// Returns a string that tells the user how to use a ring
RingBase.RING_HELP = "\nPut in the ring slot to make it work.";
```

#### RingBase.cooldown
```cs
// [IN class MyRing : RingBase]
// Sets the ammount of miliseconds to let the ring cooldown for
public overide int cooldown => 100;
```
<br>

## Methods:
#### RingBase.OnRingActivate
```cs
// [IN class MyRing : RingBase]
public override void OnRingActivate(Player player)
{
	// Code in this method runs when:
	// An instance of this is in the ring slot
	// And when the ring ability button in pressed
}

// [IN class SupernovaPlayer.PostUpdateEquips()]
if (ring != null && ring.RingCanActivate(player) && !player.HasBuff(mod.BuffType("RingCooldown")) && Supernova.ringAbilityButton.JustPressed)
{
	// Call on ring activate event
	ring?.OnRingActivate(player);
}
```

#### RingBase.OnRingCooldown
```cs
// [IN class MyRing : RingBase]
public override void OnRingCooldown(int curentCooldown, Player player)
{
	// Runs every milliseconds when the ring is in the ring slot and cooling down
}

// [IN class SupernovaPlayer.PostUpdateEquips()]
// When we have the cooldown debuff
if (player.HasBuff(mod.BuffType("RingCooldown")) && player.buffTime[player.FindBuffIndex(mod.BuffType("RingCooldown"))] != 0)
	// Call on ring cooldown event
	ring?.OnRingCooldown(player.buffTime[player.FindBuffIndex(mod.BuffType("RingCooldown"))], player);
```

#### RingBase.RingCanActivate
```cs
// [IN class MyRing : RingBase]
public override bool RingCanActivate(Player player)
{
	// Here you can do checks for if the ring can be used
	// DEFAULT = true
}

// [IN class SupernovaPlayer.PostUpdateEquips()]
if (ring != null && ring.RingCanActivate(player) 
	&& !player.HasBuff(mod.BuffType("RingCooldown")) 
	&& Supernova.ringAbilityButton.JustPressed)
```
