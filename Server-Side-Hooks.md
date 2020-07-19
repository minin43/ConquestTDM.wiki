# Server-Side Hooks Only

- **OnPlayerSound**(Player _ply_, String _format_)

Called before a player will make any form of callout (such as a damage grunt, death grunt, calling reload, etc). Returning true will prevent any sound from playing. *format* will be: selfDeath, selfDamage, teamDeath, enemyDeath, selfReload, selfSpawn, selfGrenade, or selfStep.

- **KillFeedStandard**(Attacker _att_, Victim _vic_)

Called when a player kills another player, gives *att* standard kill points. Returning true will prevent any points from being given (but still gives the player the kill) and the killfeed from displaying. Loads more variants of KillFeed\_ hooks can be found in sv\_feed.lua, all can be disabled as desired.

- **LoadMapFlags**(String _mapname_)

Called as the gamemode loads the map's flag data, if it exists. Returning a table containing flag info (as seen in sv\_flags.lua) will load that table's values, otherwise it loads the gamemode's default flag data.

- **SpawnCustomMapProps**()

Called when a map attempts to load its customization file (prop deletion, prop spawning, invisible walls) if it has one. Return true to disable customized maps.

- **StartMapvote**(Number _winningteam_, Boolean _disablerepeat_)

Called when mapvote should start (either because an RTV was called, or the game ended). Return true to disable the default mapvote. *disablerepeat* is true when a "repeat" option should be disabled, generally because an RTV vote was successful.

- **PostPerkLoading**(Table _perktable_)

Called after perks have been loaded on the server. Has no return. *perktable* can be edited to adjust perk info.

- **PreConstructAttachmentLists**(Table _manualorder_)

Called before the gamemode contructs the unlock order for all weapon's attachments (not including any manually-set). Return true to disable all automatic attachment order creation. *manualorder*, a list of weapon classes and their attachments in order (see sv_stattrak.lua for examples), can be edited to change the pre-set manual orders, and add in ones of your own.

- **PreGivePlayerKit**(Player _ply_)

Called before a player receives their kit (primary and secondary weapon, equipment, perk, weapon attachments, and weapon skins). Return true to prevent, or return a new table loadout (see the function giveLoadout in init.lua for the table structure) to provide a temporary loadout.

- **PostGivePlayerKit**(Player _ply_)

Called after a player receives their kit. Has no return.

- **PostGivePlayerLoadout**(Player _ply_)
Called after a player receives their full loadout (their kit, their model, any ammo, and all extra functions are ran on them). Has no return.

- **FinishTeamSetup**()

Called after the gamemode has set up team information (name & color). Has no return.

- **PlayerLoadedIn**(Player _ply_)

Called after a player has loaded into the game and their client is responding to net messages. Has no return.