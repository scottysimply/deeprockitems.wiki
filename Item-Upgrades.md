In Deep Rock Galactic, most of the equipment has the ability to be upgraded. You're given choices to pick higher damage, higher rate of fire, or even special effects. Weapons also gain the ability to equip "overclocks," which can introduce completely unique mechanics onto a weapon. The more impactful the overclock, (generally) the more downsides the weapon has.
***
This mod introduces 9 upgrades and 12 overclocks. Each upgrade has a list of weapons it can be equipped to. Upgrades can be viewed by hovering over the item and holding Left Shift. Each overclock is unique to a single weapon, and this can also be viewed by holding Left Shift.

### List of Upgrades
- TODO: Blowthrough Rounds
  - All shots can pierce 2 enemies. If the shot can already pierce (i.e., the bullet was a High Velocity Bullet), it will instead pierce 2 additional enemies. If the bullet type can bounce (Meteor Shot & Nazar Bullets), the bullet will also be able to bounce two more times.
  - Equippable on the Jury-Rigged Boomstick, Sludge Pump, and M1000 Classic.
- TODO: Bump Fire
  - The weapon can fire 16% faster. In the case of the charged weapons, the cooldown in-between shots is reduced.
  - Equippable on the Jury-Rigged Boomstick and M1000 Classic.
- TODO: Hot Plasma
  - All projectiles resulting from the weapon will inflict On Fire! for 3 seconds.
  - Equippable on the Plasma Pistol.
- TODO: Overtuned Nozzle
  - The velocity of all shots are increased by 1.5x.
  - Equippable on the Plasma Pistol.
- TODO: Penetration Rounds
  - All shots ignore 10 defense. If the initial hit is >= 10 damage, then the enemy will always take at least 10 damage.
  - Equippable on all weapons.
- TODO: Quick Charge
  - The weapon will charge 25% faster. Does not modify the cooldown between shots.
  - Equippable on the Plasma Pistol, M1000 Classic, and Sludge Pump.
- TODO: Small Damage Upgrade
  - Increases the Damage stat by 5. This is affected by damage modifiers & armor stats.
  - Equippable on all weapons.
- TODO: Tracer Rounds
  - Shows an outline to show the path the weapon will travel. This upgrade will show the modified trajectory in liquids as well.
  - Equippable on the Sludge Pump.
- TODO: White Phosphorous Shells
  - All enemies in a short range are inflicted with On Fire! for 6 seconds. The range is a circle with radius of ~5 blocks. 
  - Equippable on the Jury-Rigged Boomstick.
### List of Overclocks
- TODO: E-Z Explosion
  - The charged shot will explode on contact with terrain.
  - Equippable on the Plasma Pistol.
- TODO: Piercing Plasma
  - The charged shot can pierce 5 times, and can pierce terrain. The charged shot can no longer be detonated, however.
  - Equippable on the Plasma Pistol.
- TODO: Mountain Carver
  - The explosion produced from popping a charged shot can mine blocks. The explosion can **no longer** deal damage.
  - Equippable on the Plasma Pistol.
- TODO: Magnetic Pellet Alignment
  - Reduces the spread by half (from 14° to 7°).
  - Equippable on the Jury-Rigged Boomstick.
- TODO: Special Powder
  - Shots will fling the player back with heavy force. Deal 25% less damage.
  - Equippable on the Jury-Rigged Boomstick.
- TODO: Stuffed Shells
  - Doubles the amount of shots fired. Doubles spread and decreases fire rate by 25%.
  - Equippable on the Jury-Rigged Boomstick.
- TODO: AG Mixture
  - Shots are no longer constrained by gravity. Does not affect the charged shot's splatter.
  - Equippable on the Sludge Pump.
- TODO: Waste Ordnance
  - Charged shots will explode rather than splattering. This can severely impact single-target damage.
  - Equippable on the Sludge Pump.
- TODO: Goo Bomber Special
  - Charged shots will drop sludge as they travel. Reduces the damage of normal shots and charged shots no longer splatter.
  - Equippable on the Sludge Pump.
- TODO: Digging Rounds
  - Charged shots will travel through blocks.
  - Equippable on the M1000 Classic.
- TODO: Hipster
  - Increases the fire rate of the weapon. The weapon becomes impossible to charge.
  - Equippable on the M1000 Classic.
- TODO: Supercooling Chamber
  - Doubles charged shot damage. The weapon charges 1.3x slower and deals less damage.
  - Equippable on the M1000 Classic.

***
## How does it work?
Click the dropdown below to read about the logic involved in an upgrade system.
<details>
<summary>Nerd Talk</summary>
## Upgrade Systems
At its base, an upgrade system on an item requires 3 aspects. It needs to store and load data onto the item, it needs to be able to do something when that data is stored, and it needs to enable and disable the upgrade according to the user. This section will cover each section individually, however putting them together is very easy. I recommend starting with a weapon that you've already made, since this can apply to any weapon.

## Toggling Stat Changes
Let's say you created a very cool magic weapon, but you've decided that you prefer playing ranger (everyone does). You don't want to put any more effort into making a new weapon, but you don't want to give up on the magic weapon you made. Just make it toggle between magic and ranged damage!

There is a method on `ModItem` called `RightClick()` that is called when the player right clicks. This is a perfect place to toggle between item stats! Create a Boolean field called something along the lines of `rangedMode`, and set it to false by default. Override `RightClick()` like the following:
```cs
private bool rangedMode = false;
public override void RightClick()
{

}```
The flow of logic is going to be the following:
1. When the user right clicks on the weapon, toggle `rangedMode`.
2. If `rangedMode` is true:
  - Set the item's damage type to ranged
  - Make the item no longer consume mana
  - Make the item consume ammo.
    - For weapons that consume ammo, you need to set `Item.shoot` to anything above 0 (purification powder is the typical example). If the weapon shoots a predefined projectile, you have override `ModifyShootStats()` and change the `type` in there. This is an exercise for the reader.
3. If `rangedMode` is set to false:
  - Set the item's damage type to magic
  - Make the item consume mana
  - Make the item no longer consume ammo.
4. I recommend moving the preceding code into its own method. This means we're not so limited on when we call the code.
</details>