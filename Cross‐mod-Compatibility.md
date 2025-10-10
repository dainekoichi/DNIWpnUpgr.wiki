> **NOTE: Instructions in this page will assume you have the knowledge to implement cross-mod calls, and of course, that included intermediate mod development knowledge, and obviously, C#!**

Equipment Upgrade now has cross-mod compatibility Mod Calls! If you plan to make a mod with higher rarity or want to develop compatibility, you can refer to the mod calls below.

## How the Tier System checks for an item's tier:
1. If rarity is less than gray (used by Expert and Master items), it returns the maximum available rarity.
2. If rarity is gray (-1), it returns 0.
3. If rarity ranges from White (0) to Purple (11), it returns the respective tier from its rarity.
4. If none were returned from the past cases, this will trigger the lookups.
   1. **Item type overrides**
   2. **Mod tier logic lookup**
   3. **ModRarity lookup**

Do note that items with ***vanilla rarity will always be handled on steps 1-3!***

## AddJewelAndRarityToTier(int tier, int rarity, int type)
**THIS IS THE MOST IMPORANT PART IF YOU HAVE CUSTOM MOD RARITIES IMPLEMENTED!**

Adds a Magnificite (or any other item you want, really) into the tier lookup table, with its rarity included.
With an example for Calamity:

`Mod.Call("AddJewelAndRarityToTier", 12, CompatMod.Find<ModRarity>("Turquoise").Type, ModContent.ItemType<Upgrade12Calamity>());`

This registers into Tier 12, using the Turquoise Rarity, with the respective Calamity-exclusive Magnificite.

## AddItemTypeToTierOverride(int tier, int type)
This overrides an item's tier, and will look up on this instead of checking its rarity.

## AddModCustomLookup(string modName, Func<Item, int> modLookupFunc)
This allows for a specific mod to implement custom logic when looking up an item's tier.