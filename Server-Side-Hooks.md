# [](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/9/9f/NewerServer.png) Server-Side Hooks Only [](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/9/9f/NewerServer.png)

### Overview
This page is directed at developers who want to edit the gamemode for their server in some manner. If you feel any hook is missing and should be added, open an issue in the Issues tab.

***

![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/0/0d/NewerShared.png) Shared

![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/9/9f/NewerServer.png) Server-only

![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/9/90/NewerClient.png) Client
    OnPlayerSound
        - Called before a player will make any form of callout (such as a damage grunt, death grunt, calling reload, etc)
        - Returning true will prevent any sound from playing
        - Has two args:
            1. Player - entity - the player about to make the sound
            2. Sound Type - string - the sound type about to be played, this will be either: selfDeath, selfDamage, teamDeath, enemyDeath, selfReload,
                            selfSpawn, selfGrenade, or selfStep
    KillFeedStandard
        - Called when a player kills another player
        - Returning true will prevent any points from being given (but still gives the player the kill) and the killfeed from displaying
        - Has two args:
            1. Player Attacker - entity - the player who earned the kill
            2. Player Victim - entity - the player who died
        * Loads more variants of KillFeed_ hooks can be found in sv_feed.lua, all can be disabled as desired
    LoadMapFlags
        - Called as the gamemode loads the map's flags
        - Returning a table containing flag info (as seen in sv_flags.lua) will load that table's values, otherwise it loads the gamemode's default flags
        - Has one arg:
            1. Map Name - string - name of the map currently loaded
    SpawnCustomMapProps
        - Called when a map attempts to load its customization file (prop deletion, prop spawning, invisible walls) if it has one
        - Return true to disable customized maps
        - Has no args
    StartMapvote
        - Called when mapvote should start (either because an RTV was called, or the game ended)
        - Return true to disable the default mapvote
        - Has two args:
            1. Winning Team - integer - Either 1 or a 2, whether team 1 (red team) won, or team 2 (blue team) won
            2. Prevent Repeat - boolean - whether the mapvote should include its "repeat" option (its disabled when an RTV is called)
    PostWeaponBalancing
        - Called after the weapons have had their balancing values applied
        - Has no return
        - Has no args
    PostWeaponFixing
        - Called after weapon base fixes and non-balancing edits are made to weapons
        - Has no return
        - Has no args
    PostPerkLoading
        - Called after perks have been loaded on the server
        - Has no return
        - Has one arg:
            1. Perk Table - table - table of the default perks, can be edited to adjust perk info
    PreConstructAttachmentLists
        - Called before the gamemode contructs the unlock order for all weapon's attachments (not including any manually-set)
        - Return true to disable all automatic attachment order creation
        - Has one arg:
            1. Manual Attachment Unlock Order - table - list of weapon classes and their attachments in order (see sv_stattrak.lua for examples)
    PreGivePlayerKit
        - Called before a player receives their kit (primary and secondary weapon, equipment, perk, weapon attachments, and weapon skins)
        - Return true to prevent, or return a new loadout as a table (see the function giveLoadout in init.lua for the table structure)
        - Has 1 arg:
            1. Spawning Player - entity - the player we're giving the loadout to
    PostGivePlayerKit
        - Called after a player receives their kit
        - Has no return
        - Has one arg:
            1. Spawning Player - entity - the player we gave the loadout to
    PostGivePlayerLoadout
        - Called after a player receives their full loadout (their kit, their model, any ammo, and all extra functions are ran on them)
        - Has no return
        - Has one arg:
            1. Spawning Player - entity - the player we gave the loadout to