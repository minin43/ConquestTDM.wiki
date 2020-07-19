# Server-Side Hooks Only

- **OnPlayerSound**(Player ply, String format)

Called before a player will make any form of callout (such as a damage grunt, death grunt, calling reload, etc). Returning true will prevent any sound from playing. *format* will be: selfDeath, selfDamage, teamDeath, enemyDeath, selfReload, selfSpawn, selfGrenade, or selfStep

- **KillFeedStandard**(Attacker att, Victim vic)

Called when a player kills another player, gives *att* standard kill points. Returning true will prevent any points from being given (but still gives the player the kill) and the killfeed from displaying. Loads more variants of KillFeed\_ hooks can be found in sv\_feed.lua, all can be disabled as desired

- **LoadMapFlags**(String mapname)

Called as the gamemode loads the map's flag data, if it exists. Returning a table containing flag info (as seen in sv\_flags.lua) will load that table's values, otherwise it loads the gamemode's default flag data.

- **SpawnCustomMapProps**()

Called when a map attempts to load its customization file (prop deletion, prop spawning, invisible walls) if it has one. Return true to disable customized maps.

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