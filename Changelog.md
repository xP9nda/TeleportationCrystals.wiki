### 1.1.1 (31 Dec 2024)
- Fixed a bug where a crystal with infinite uses showed the number of uses as 0 before it's location was set

### 1.1.0 (31 Dec 2024)
- Teleportation crystals now save player's pitch
- Teleportation crystals now save player's yaw
- Teleportation crystals can now have infinite uses (provide "inf" or "infinite" as uses in the give command)
- Added a message for if an invalid uses is provided in the give command
- Maximum number of allowed uses for crystals is now 2,147,483,647
- Updated the info command to be more descriptive and show the plugin version the server is running
- The world of saved locations can now be added to the lore of teleportation crystals
- Added bStats metrics
- Fixed empty lore lines not showing by adding a space to the empty strings in the config

### 1.0.1 (4 June 2023)
- Fixes a bug where using the command to give a player a crystal with a different number of uses than the default would change the amount of uses in the crafting recipe

### 1.0.0 (3 June 2023)
- Initial release of TeleportationCrystals