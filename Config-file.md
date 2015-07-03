- This document is WiP, and has not been corrected for typos or anything yet

This GGreg (GalacticGreg) overhaul for GT5 uses a totally different approach, and a much more complex config file than before.

First things first, if you just install GGreg by itself, it will try to register GalacticCraft GalacticCraft-Planets, GalaxySpace and the EndAsteroid module. If you don't have/want some or all of these, just disable them.


# GalacticGreg.cfg
The following config sections/values can be found in GalacticGreg/GalacticGreg.cfg

## Section debug
**PrintDebugMessagesToFMLLog**
This will print debug messages to your forge logfile. It's not recommended to enable this on a server, as it might cause a lot of spamming

**PrintTraceMessagesToFMLLog=false**
If you want to know what's happening behind the scenes, you should enable this. But be warned: This can, and will, cause logfiles beyond 100mb within minutes. You have been warned 

**ProfileOreGen**
If enabled, it will meassure the time of every asteroid/orevein generation cycle in every dimension. You can get the results either by setting B:PrintDebugMessagesToFMLLog_false to true, or ingame with /ggregprofiler

**ReportOreGenFailures**
If something goes wrong with the oregen, you can enable error logs for that (Todo: add examples)

**QuietMode**
If you don't want any info-messages from GGreg, set this to true. You'll only see warnings, fatal errors and errors on the console and in your logfile

## Section extras
**CustomLootChest**
If you wish to use your own chest as loot-chest in asteroids, you can specify it here. The only requirement is that the target block must implement the IInventory Interface. For example, if you happen to have AE2 installed, try this: **S:CustomLootChest=appliedenergistics2:tile.BlockSkyChest**

**EnableAEExportCommand**
If set to true, the /exportae command will be available ingame. Will only work if AE2 is installed, obvisously
(Function is WiP; 03.07.2015)

**LootChestsEnabled**
Enables/disables the dungeon-chest generator system for asteroids. New config values will be generated in the *WorldGeneration.cfg* if set to true. 

**SchematicsEnabled**
Enable the experimental Schematics-handler to spawn exported schematics in dimensions. Doesn't do anything yet, but is required for the AEExport command to work (Function is WiP; 03.07.2015)

## Section buildinmods
This section lets you enable/disable the build-in Dimension-definitions for some mods. If you don't like the way they are defined, just disable them and register those in your own mod. (Hint: You probably should take a look at ModRegisterer.java)

## Section main
**IHaveConfiguredEverything**
If you forget to set this to true, GGreg will not load anything, and won't alter the existing WorldGeneration.cfg. This was added to make sure people will read the Wiki instead of just updating GGreg, and complaining about "IT DUN WORK, HALP" afterwards


# GregTech/WorldGeneration.cfg
The following settings can be found in GregTech's worldgeneration config. They are dynamically generated, depending on how many mods/dimensions you register 

## Section asteroids
This section will be populated with the config blocks for each dimension, grouped by mod.
So every dimension which is enabled for asteroids, will have its own section here.
Possible config settings that might occour:

**SizeMin**
The minimum size the asteroid can have

**SizeMax**
The maximum size the asteroid can have

** A note about the size **
The default generator will generate simple ellipsoid-shaped asteroids. The **diameter** of these asteroids will be randomly selected between (10+SizeMin) and (10+SizeMax). That means, SizeMin=10 | SizeMax=15 will generate asteroids between 20 and 25 blocks in diameter. Don't go up too far with SizeMax, it may cause OutOfMemory errors

**Probability**
The probability (chance) that an asteroid will spawn. The higher this number is,
the less frequent asteroids will appear

**SpecialBlockChance**
(Only used if at least one special block has been defined)
Chance in percent for every block to become a "special block". These blocks can/must be defined via the GGreg API

**orespawn: BaseOreChance**
(Only used if at least one OreVein is enabled)
The base chance for every block of the asteroid to become an ore block of the primary/secondary group.
The value is in percent

**orespawn: PrimaryToRareOreOffset**
(Only used if at least one OreVein is enabled)
The offset from BaseOreChance for every block of the asteroid to become an ore block of the sporadic around/inbetween group.
If you set BaseOreChance to 5, and PrimaryToRareOreOffset to 2, every block will have a 7% chance to become an ore block of either 
sporadic around/inbetween (50/50)

**orespawn: SmallOreChance**
Obviously what this does. Chance is in percent (0-100). Set to 0 to disable small ores

**orespawn: ObeyHeightLimits**
(Only used if SmallOreChance > 0)
If set to true, the small ores will only spawn in their defined min/max heights. If set to false,
they can and will spawn everywhere from 0-255 (If enabled in that dimension of course)

**orespawn: OresOnlyInsideAsteroids**
If set to true, no ores will generate on the asteroid's shell


## Loot chests
**loot: LootChestChance**
The chance per asteroid to generate a loot chest. Note that *this* value ranges from 0 to 1000, which means if you set 50 here, it will
be a 5% chance *per asteroid*. The loot chest will randomly spawn somewhere *in* the asteroid. it will never be visible from the outside,
and you need some kind of luck, or mine the whole asteroid to find the chests (if one has been generated).
Set to 0 to disable loot chests

**loot: LootChestTable**
(Only used if LootChestChance is > 0)
The loot-table that shall be used to generate items. Valid values are:

- 1: Mineshaft Corridor
- 2: Pyramid Desert Chest
- 3: Pyramid Jungle Chest
- 4: Pyramid Jungle Dispenser
- 5: Stronghold Corridor
- 6: Stronghold Library
- 7: Stronghold Crossing
- 8: Village Blacksmith
- 9: Bonus Chest
- 10: Dungeon Chest

If any other number is used, it will default back to 1 (Mineshaft Corridor)


**loot: LootChestItemCount**
(Only used if LootChestChance is > 0)
The number of items to generate in the chests

**loot: RandomizeLootItemCount**
(Only used if LootChestChance is > 0)
If set to true, the chest will contain a random amount of items between 1 and LootChestItemCount.


## Special config values
There is an option in the API to generate asteroids in normal dimensions, like the floating islands from tinkers construct.
If you happen to have such a dimension, the following additional config values will appear:

**floating: OreGenMaxY**
The maximum Y-Level for the OreVein-Generator to do its work. Keep below FloatingAsteroidMinY to avoid oreveins overwriting floating asteroids

**floating: FloatingAsteroidMinY**
The minimum Y-Level for asteroids to be generated. Asteroids wont overwrite existing blocks, but they might cause 
strange looking "there is something stuck in that mountain" structures. Always keep this at least +1 above OreGenMaxY!


## Orevein config
The regular ore-veins (And small ores) will have one boolean flag for each dimension that has been defined via the GGreg API. The name is composed like this:

B:[modname]_[dimensionname]_false=false

This means that every new dimension that will be added to your modpack, won't spawn or generate any ores;
You have to enable those manually.