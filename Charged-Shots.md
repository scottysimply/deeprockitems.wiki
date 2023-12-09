Charged shots are a very common theme in Deep Rock Galactic weapon design. If you hold down the fire button, the weapon will do something different: Some weapons even require left click to be held down to perform their functions.
***
### Weapons
The following weapons in this mod implement charged shots:
- TODO: M1000 Classic
    - The M1000 Classic can fire shots semi-automatically. If the use bind is held, the weapon will charge up. When the charged shot is released, it fires faster, deals more damage, and penetrates enemies.
- TODO: Sludge Pump
    - The Sludge Pump can fire shots semi-automatically. If the use bind is held, the weapon will charge up. When the charged shot is released, it inflicts Venom for longer, deals more damage, and splatters on impact.
- TODO: Plasma Pistol
    - The Plasma Pistol can fire shots semi-automatically. If the use bind is held, the weapon will charge up and fires once charged. Charged shots move slower and deal more damage. Hitting this charged shot with an uncharged shot will make it explode, dealing heavy damage to targets in a large range.
***
## How does it work?
Click the dropdown below to read about the logic of charged shots, and learn how to implement your own!
<details>
<summary>Nerd Talk</summary>

### How it works
Charged shots work on the basis of what is called a "held projectile<sup>1</sup>." The item never fires the bullet itself; a projectile instead pretends to be the item. This held projectile instead spawns the "shot" projectile.

### Held what now?
Alright, this is going to get a little complicated, but I promise you, this is one of the simpler aspects of this mod. If you have modding experience, this should make sense. This section assumes around 10 hours experience or more in modding.

`Item` has a special property called `Item.channel`. What this means is that the weapon will stay in the "use" state under the condition that:
> 1. Use (left click) is still being held down; and
> 2. `Item.useTime` is still greater than 0.

If we make it so that the projectile keeps `Item.useTime` above 0, then the weapon will stay active so long as we hold left mouse. This is the key of a held projectile. Let's make one!

### A held projectile!
A held projectile can be applied to any weapon that typically shoots a projectile. For whichever item you want to fire a held projectile, make sure that `Item.channel = true;` is added in `SetDefaults()`. Be warned: Natively, a held projectile will override autoswing, such as through `Item.autoReuse` or the 1.4.4 setting. 

Make a new projectile, give it a memorable name like `HeldProjectile`. Give it whatever `SetDefaults()` you want to get it, however make sure that somewhere in `SetDefaults()`, you set `Projectile.timeLeft` to be some high number, let's say 300--5 seconds. `AI()` requires some custom logic so I would paste the following code in, however I recommend trying to make sense of it below, first.

```cs
const int CHARGE_TIME = 20;
public override void AI()
{
    if (Main.myPlayer == Projectile.owner)
    {
        if (!Main.LocalPlayer.channel)
        {
            Projectile.Kill();
            return;
        }
        Main.player[Main.myPlayer].itemTime = Main.player[Main.myPlayer].itemAnimation = 2;
        Projectile.Center = Main.LocalPlayer.Center;
        if (Projectile.ai[2]++ >= CHARGE_TIME)
        {
            Projectile.velocity = Projectile.velocity.Length * Main.LocalPlayer.Center.DirectionTo(Main.MouseWorld);
            Projectile.NewProjectile(Projectile.GetSource_FromThis(), Main.LocalPlayer.Center, Projectile.velocity, ProjectileID.WoodenArrowFriendly, Projectile.damage, Projectile.knockBack, Main.myPlayer);
            Projectile.Kill();
        }
    }
}
```
What the code above does, in simpler terms, is essentially:
1. Check the player. See if this is _our_ player (`Projectile.AI()` runs on all clients!). If it isn't our player, then we shouldn't do any logic pertaining to that player.
2. If our player is no longer channeling (holding down left click), then we kill the projectile. This makes a full charge have to occur for the projectile to spawn.
3. Set the item's `useTime` and `useAnimation` to be 2. This keeps the weapon active and makes sure it is animated correctly. If we set it to 1, the projectile would die too soon.
4. Update the projectile's position. This held projectile will spawn a wooden arrow from the projectile's center. You typically want a projectile to spawn from the item, unless you're making the Dredge from Dead by Daylight.
5. This is the most complicated section of this tutorial, so this will be multi-step.
   - [Timers](https://github.com/tModLoader/tModLoader/wiki/Time-and-Timers) work by incrementing a value in any code that is called once per frame, such as an `AI()` method. `if (Projectile.ai[2]++ >= CHARGE_TIME)` is just a way of one lining the incrementation & timer check.
   - `Projectile.ai` is an array of 3 floats which automatically get synced to all multiplayer clients. For _this_ specific use-case, we have already verified the client that spawned the projectile, however it is good practice to sync to the server regardless. Unless you're pressed for `Projectile.ai` slots, it's a good idea to have it, even if you won't necessarily use it.
   - `CHARGE_TIME` is the time that it will take for the projectile to spawn, in ticks. This value can be changed to allow for a projectile to spawn sooner or later. Just remember that 60 ticks = 1 second.
6. The next segment of code is pertaining to spawning a new projectile. Setting `Projectile.velocity` in the manner done above makes sure the projectile travels toward the cursor. We then spawn the projectile, and kill the held projectile as it no longer serves any purpose.
***
1. "Held projectile" actually refers to something very specific, however the term has been misused so much that it can also mean a projectile that detects if click is held.
</details>