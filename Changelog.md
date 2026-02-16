### v3.1
* Updated to tModLoader v2025.12.3.0
* Updated Calamity Compat due to other mod's rarity changes

### v3.0 - Do It All Over Again!
* Upgrade system changes:
  * The basic upgrade system now uses tiers (still based on rarities)
    * This ensures that modded rarities do not clash with each other
    * Mod has built-in Calls for cross-mod compatibility ie. adding their own mod rarities into Equipment Upgrade's Tiers
    * Equipment and Magnificite tiers are shown in the tooltip (configurable)
  * New mechanics:
    * Ranks - Equipment can now rank up three times in exchange for resetting the upgrades
    * Inheritance - Move upgrades from one item to another
    * Removed double downgrade mechanic
* UI tweaks and fixes:
  * Can now Shift-Click items into and out of the UI
  * Item tooltips are now displayed again while in the UI slots
* Configs:
  * New server configs to enable/disable some base upgrade effects
  * Adjusted drop mechanics to be simpler to configure
* Item changes:
  * The Reliquary Manibus is now replaced with the Ethereal Shrine
  * Most items now stack up to 9999
  * Modified rarities of some of the materials
  * Updated sprites for most of the items (thanks PADS)
* Tweaked Infused mob spawning, should be less buggy with Vanilla bosses at least
* New sprites!

### v2.4
* Migrated to tML v2025.7.3.0 - 1.4.4.9
* Fixed auto-roll calculation
* Fixed infused mob desync in multiplayer
* Fixed the REALLY buggy speed upgrades
* Server-side configs (success percentages and drops)
  * Drop rates and upgrade rates can now be adjusted
* Armor Extension - Sentry Slot
* Thorium Armor Extensions
  * Bard stats (Symphony Damage/Crit, Empowerment Duration, Max Inspiration)
  * Healer stats (Radiant Damage/Crit, Additional Healing)
* Mod icon update!

### v2.3
* Migrated to tML v2023.6.25.32 - 1.4.4.9
* Localization overhaul (due to tModLoader update)
* Added hardcoded blacklist of NPC IDs to prevent infusion (like Skeletron&Prime Hands, etc.)
  * Note that this blacklist will only include Vanilla NPCs.
* Nerfed infused mob stats:
  * Removed defense improvement
  * Damage increase: From 50% -> To 25%
  * Health increase: From 100% -> To 50%
* Disabled upgrading of Last Prism (for now, to prevent wasting upgrade materials on it)
  * This is due to the Last Prism having its own damage calculation, either base Terraria or tModLoader issue

### v2.2
* Added auto-roller function to Extensions UI
* Hide crafting window when any mod UI is displayed
* Adjusted and fixed incorrect flat damage scaling in upgrade
  * From 0.75 to 0.5 in Normal
  * From 0.1 to 1 in Expert

### v2.1
* Reworked cross-mod compatibility, future cross-mod implementations with custom rarities should be a little easier to implement
* Fixed mod crash when Calamity is present

### v2.0.2
* Fixed major issues with Language file

### v2.0.1
* Fixed issue with normal mobs not dropping anything related to the mod
* Adjusted and simplified drop rates to Normal vs. Expert

### v2.0
* Changed mod icon
* Fixed Infused mobs not dropping any Extensite
* Fixed issue with summons not having increased damage from upgrades
* More internal internal code changes

### v1.11.0.1
* Fixed Language issue that caused item to show up with raw class names

### v1.11
* Implementation Language Localization system for allowing accessible translations
* Fixed Dull EX Stone drop, should be bosses only
* Fixed Catalyst detection issues
* Lots of internal code changes

### v1.10
* Migrated to tML 1.4
* Removed Occludite (obsolete item)

### v1.9.2.4
* Fixed crash when upgrading while having empty extensions locked
* Minor mod icon update

### v1.9.2.3
* Fixed crash when applying extension without any equipment
* Fixed Shadowspec rarity errors

### v1.9.2.2
* Fixed crash when detecting rarity of non-Blood Orange items for Thorium

### v1.9.2.1
* Fixed bug in Thorium item requirement for Blood Orange rarity

### v1.9.2
* Fixed crash when both Calamity and Thorium are present
* Adjusted rarity of Thorium (Primordial) Magnificite

### v1.9.1
* Added Thorium compatibility

### v1.9
* Extension changes
  * Extension values are generally nerfed
  * Added selective Extension locking
  * Removed Occludite requirement
* Occludite can be recrafted to Extensite
  * Will be removed next major version
* Added Mod Config for customizing UI Text Colors

### v1.8.0.1
* Fixed Calamity item rarity checking

### v1.8
* Fixed item rarity checking due to bug with junk rarity items
* Added auto-roller for Upgrade

### v1.7.2.2
* Fixed Extensions UI not showing the 4th Extension on armor

### v1.7.2.1
* Removed debug text when applying Extensions to items

### v1.7.2
* Fixed defense calculation for equipment
* Accidentally added EX to armor after a certain version, but now has an effect: an extra Extension slot!

### v1.7.1
* Migrated to tModLoader 0.11.7.5
* Fixed Buffer Catalyst recipe
* Disabled attack speed increase on ranged weapons for now
* Nerfed defense increase on ugpraded armor

### v1.7 - Calamity Compatibility!
* Added new items and recipes based on Calamity mod
* Code cleanup and shortening
* Added Mod Config to automatically display Upgrade/Extension info on tooltips

### v1.6.0.5
* Fixed and updated UI text

### v1.6.0.4
* Added title for which interface is opened

### v1.6.0.3
* Removed debug text on player hit

### v1.6.0.2
* Fixed major errors regarding dodge, survival, and immunity frame mechanics
* Fixed unloading issues
* Fixed armor checking

### v1.6.0.1
* Fixed UI bugs

### v1.6 - Extensions!
* Migrated to tModLoader 0.12.6
* Added the Extension system
  * Added items
    * Extensite
    * Negative Extensite
  * Added Extensite-infused Mobs
* Changed Reliquary Ritus to Reliquary Manibus
  * Changed sprite from staff to hammer
  * Now needs anvils while holding the item to function
  * Needs to be in range of the anvil to keep the interfaces open
* Added hotkey for toggling functions and tooltips
* Upgrade system changes/fixes
  * Nerfed flat damage increase
  * Fixed wrong start of success rate decrease on specific upgrade level
  * Fixed overleveling issues
* UI revamp to feel more like Goblin Reforge
  * No more background and borders; less intrusive
  * Color-coded item slot backgrounds

### v1.5.0.2
* Fixed Expert mode drops
  * Treasure Bags now drop the following
    * Jewels of Magnification (always drops 1, multiple by chance)
    * Energy Runes (drops multiples by chance)
    * Dull EX Stone (very low chance)

### v1.5.0.1
* Fixed drop rate for Dull EX Stones
* Changed icon

### v1.5
* Migrated to tModLoader 0.11.5
* Changed sprites and names for several items
* Fixed Energy Rune problem with Max Stacks mod, it should now still require 50 Energy Runes
* Fixed UI/text bugs
* Fixed upgrade speed increase bug
* Changed several texts in UI
* Changed Limit Break item obtain method
* Improved success rates for upgrading
* Energizing now has effect on armor
* Added new mechanic: EX Upgrade (for weapons only)

### v1.4.0.2
* Fixed Hellstone Upgrade Jewel rarity
* Fixed a few UI element bugs
  * Added number of jewels consumed on upgrade
  * Fixed Energize tooltip, showing that it needs +10 or higher when it already is
* Changed "Upgrade Jewels" to "Magnificite"
* Changed icon (Got tired of the recolored Terra Blade)

### v1.4.0.1
* Fixed compatibility issue with ExperienceAndClasses mod

### v1.4 - And you thought this mod was dead?
* Migrated to tModLoader 0.11.4
* Added Magnification Coatings, craftable items which can increase the max upgrade cap of an item!
* Adjusted recipes (most hardmode jewels require more Magnification Jewels and give the amount required)
* Improved catalyst effect rates
* Improved upgrade success rates
* Adjusted energizing mechanics
  * Energizing is now fool-proof, it won't break items anymore!
  * Energizing now needs max stack of Energy Runes
  * Energy Runes now drop upon death (unaffected by multipliers)
* Adjusted drop rates
  * Bosses have significantly higher drop rates, and will now more drop jewels and runes

### v1.3.2.1
* Fixed another interface bug

### v1.3.2
* Fixed success mechanic
* Fixed interface bug
* Toned down jewel amount requirement & adjusted drop rate for jewel

### v1.3.1
* Adjusted energizing-related mechanics
* Fixed Energy Rune description

### v1.3.0.2
* Changed Luminite Upgrade Jewel ingredient from Luminite Bar to Luminite Ore

### v1.3.0.1
* Reliquary Ritus now compatible with Power Attacks

### v1.3
* Added Energy Runes, which can upgrade equipment one more time after +10!
* Catalysts can only break upon non-successful upgrades
* Adjusted recipe for catalysts
* Adjusted drop rates for jewels
* Changed 'Reliquary Crux' to 'Reliquary Ritus'

### v1.2.4
* Now uses multiple jewels

### v1.2.3.2
* Fixed Buffer Catalyst bug (again)

### v1.2.3.1
* Fixed weapon scaling 

### v1.2.3
* Added additional flat damage
* Added expert scaling
* Fixed incorrect recipe for High Metal Upgrade Jewel

### v1.2.2
* Improved item detection (should work with Reforge Armors by Dark-Assassin)
* Added additional defense (+0.5 per upgrade level)

### v1.2.1
* Fixed bug where Buffer Catalyst does not work

### v1.2.0 - Catalysts and armors
* Replaced Omen Nullifier with catalysts
* Armors are now upgradeable, giving up to 40% more defense

### v1.1.2 - Oops, that was embarrassing
* Removed debug texts

### v1.1.1
* Fixed crashes with Rarity 11 weapons, for now these will be treated liek Rarity 10 weapons
* Fixed bug where the calculation uses the weapon's rarity after being modified

### v1.1.0 - Overhaul of changes!
* Upgrade jewels are now tiered
* Upgrade success rate mechanic changed
* Max upgrade weapons now deal 35% more damage instead of 100%
* Max upgrade weapons are now 15% more faster to use

### v1.0.1
* Fixed multiplayer bug

### v1.0
* Initial Version