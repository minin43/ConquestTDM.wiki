# Client-Side Hooks Only

- **ReceivedUnlockedWeapons**()

Called after the client has received a table from the server of the player's unlocked weapons. Called in the net.Receive of "GetUnlockedWeaponsCallback" in cl\_loadout\_setup.lua, which populates a handful of tables with weapon classes. Has no return.