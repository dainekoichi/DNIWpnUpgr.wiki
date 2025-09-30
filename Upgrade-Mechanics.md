## Upgrade Basics
To start upgrading your equipment, you will need the following:
* Magnificite (crafted from Jewel of Magnification)
* Ethereal Shrine

You may interact with the Shrine to make interface below your inventory appear:

![](https://i.imgur.com/EkRf7H6.png)
* **Green Slot:** Equipment
* **Yellow Slot:** Magnificite
* **Red Slot:** Catalysts


Once any equipment is inserted, it will tell which the minimum rank of Magnificite is required.

![](https://i.imgur.com/zVbodcE.png)


Once valid Magnificite has been inserted into the proper slot, it will show you the success rate.
With this, you can now proceed with the upgrade.

![](https://i.imgur.com/TKlF5Ck.png)


## Upgrade Success Rates Calculation and Failures
Success rate by default is always **100%**.

However, attempting to upgrade to +6 or higher, the success rate gets lowered by a small amount per level.

If the upgrade attempt fails, your equipment gets downgraded by 1.

To increase success rates, you can do the following:
* Use higher tier Magnificite. These provide a fixed increase for each rarity level the Magnificite is higher than the equipment.
* Use Catalysts.

## Upgrade Values and Scaling
Weapons get increase damage and speed, while armors get increased defense. Note that there is a different scaling between Normal and Expert worlds.
Below are reference values for the increase of each equipment.
| Bonus                      | Normal | Expert |
|----------------------------|--------|--------|
| Weapon Damage (Flat)       | 2.5%   | 3%     |
| Weapon Damage (Percent)    | 0.5    | 1      |
| Weapon Speed (caps at +10) | 1.5%   | 2%     |
| Armor Defense (Flat)       | 0.5    | 0.7    |
| Armor Defense (Percent)    | 1%     | 2%     |

## Catalysts
Upgrade catalysts help upgrades in a different manner. They can either increase or decrease your success rate with matching trade-offs.

To note, catalysts have a chance to be consumed when the upgrade fails!

Here are the effects of each catalysts:
* **Ease Catalyst:** Allows usage of Magnificite one rarity lower than the original
* **Refuse Catalyst:** Gives a chance to prevent Magnificite consumption
* **Rise Catalyst:** Increases success rate by 10%
* **Buffer Catalyst:** Prevents downgrades upon upgrade failure
* **Phantom Catalyst:** Decreases success rate by 15% but does not consume Magnificite
* **Chance Catalyst:** Randomizes success rate
* **Force Catalyst:** Gives a chance to upgrade twice instead of once
* **Precision Catalyst:** Increases success rate by 15% but lowers max success rate

Aside from the catalysts above, any vanilla gem can be used as an upgrade catalyst. These give 5-10% increase in success rate, randomly determined once the upgrade process starts. These are **ALWAYS** consumed upon use.

## Energizing
Energy Runes, when inserted in the yellow slot of the upgrade interface, will allow you to further push the upgrades of your equipment which are **at least +10**. 

Do note that Energizing requires a full stack of 50 Energy Runes.

Once an item is Energized, it's percentage bonus will gain a multiplicative bonus.
* **Normal**: 40%
* **Expert**: 60%

For example:
* A weapon is currently **+10** and gets Energized.
* The new percent damage increase in a normal world will be ((2.5 * 10) * 1.4) -> 25 * 1.4 -> 35% increase instead of the normal 25%.

## Limit Breaking
Resplendite, when inserted in the yellow slot of the upgrade interface, will you to increase the upgrade cap of your equipment.

Each Limit Break will increase your upgrade cap by 5, up to 3 times.

With Max Limit Break, your equipment can be upgraded up to +25!

## EX Upgrading
EX Upgrading is the one of the last upgrade mechanics for equipment.

Bosses will have a low chance of dropping a Dull EX Stone. Craft this into a usable EX Stone to be able to EX Upgrade your weapon.

However, EX Upgrade requires the following:
* Max Limit Break
* Max Rank
* Energized

Once an item has been upgraded to EX level, it will have **EX** in the end of its name instead of **+n**. Any tooltip indicators for limit breaks and energize will not show up anymore. EX weapons will have significant boost in damage, while EX armor will have an extra [Extension Slot](https://github.com/dainekoichi/DNIWpnUpgr/wiki/Extensions#extension-basics).

An important thing to note is that EX equipment **cannot be used to [Inherit](#Inheritance) to another equipment!**

## Ranks
As for 3.0, equipment can now have ranks, displayed beside the item's level. In exchange for resetting all upgrades and a Stellar Stone, equipment can rank up once, with the requirement that the equip is EX. The following bonuses are given for each rank:

* Weapons
  * Rank C: 20% Final Damage
  * Rank B: 20% Critical Damage
  * Rank A: 30% Final and Critical Damage
  * **Total: 50% Final and Critical Damage**
* Armor
  * Rank C: 5% Damage Reduction
  * Rank B: 5% Critical Chance
  * Rank A: 5% Damage Reduction and Critical Chance
  * **Total: 10% Damage Reduction and Critical Chance**
 
## Inheritance
As of v3.0, upgrades can now be transferred from one equipment to another! There are two types of inheritance:
* Via Crafting: When new equipment is crafted using other equipment that contain upgrades, the resulting equipment will completely inherit the highest upgrades from all the other equipment. It will use the highest values from each equipment consumed.
* Via the Shrine: You may directly inherit an equipment by putting it in the Jewel slot of the Upgrade interface. There are caveats to this process:
  * EX equipment are considered "sealed" and thus cannot be used for inheritance!
  * Energize does not get inherited.
  * Ranks and Levels have a chance to fall off when inheriting to a higher rarity; the higher the tier difference, the lower the success rate per rank and level.

## Auto-Upgrade
As of v1.8, the Upgrade interface can now do multiple attempts in 1 press!
Just indicate the level you want to stop it to, and it'll instantly process all your attempts, until it reaches the desired level or it cannot upgrade anymore.

![](https://i.imgur.com/ANMkXge.gif)