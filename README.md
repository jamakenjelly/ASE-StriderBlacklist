# ASE-StriderBlacklist

Controls what an allow-listed dino (default: Tek Strider) is allowed to keep from harvesting. Create a folder in the dino's inventory (default 'harvest') and drag in one of each resource you want KEPT - everything else is blocked before it enters the inventory, with a periodic sweep as a backstop. Note the folder is a KEEP list, not a block list. Fails safe: no folder or an empty folder does nothing, and items in the folder, equipped items, blueprints and engrams are never removed.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `Enabled`: Master switch. false = the plugin does nothing at all.
- `FolderName`: Name of the folder to look for inside the dino's inventory. Case-insensitive. Must match exactly otherwise (no spaces).
- `DryRun`: true = log what WOULD be removed, remove nothing. false = actually remove. Ships false now that it is verified. Set true again if you ever change the folder setup and want to re-check before it acts.
- `BlockOnAdd`: Refuse non-whitelisted items BEFORE they enter the inventory, rather than only removing them afterwards. CONFIRMED WORKING on this cluster - the log line "blocking via IncrementItemTemplateQuantity" proves harvesting...
- `CheckIntervalSeconds`: How often the backstop sweep runs, in seconds. The sweep only matters for items that got in some other way; with BlockOnAdd working it will usually find nothing. Lower = more responsive, higher = less work on a busy...
- `LogDecisions`: Logs folder status per dino and each removal. Useful while setting up; turn off once you are happy to keep the log quiet.
- `AllowedDinoClasses`: WHICH DINOS THIS APPLIES TO. Works for ANY dino, not just the Strider - add as many blueprint paths as you like and each one is filtered independently, using its OWN inventory folder. A Doedicurus with a "harvest"...
- `ProbeHarvestDamage`: DIAGNOSTIC ONLY - leave false. Logs what ARK's harvest-damage call looks like, to investigate whether harvesting damage could be suppressed so nodes are not destroyed at all. That was tested and ABANDONED: ARK...
- `ProbeMaxLines`: Cap on probe log lines, so the diagnostic above can never spam the log. Irrelevant while ProbeHarvestDamage is false.

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/StriderBlacklist/` and run `plugins.load StriderBlacklist` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
