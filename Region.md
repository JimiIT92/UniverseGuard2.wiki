A Region is an area of the world that has its own flags and its own properties. There are currently two types of Regions:
*  **_[Local Region](https://github.com/JimiIT92/UniverseGuard2/wiki/Local-Region)_**: a Region bounded between two points. Is essentially a rectangle with its own flags and its own properties. Since is limited it has some unique properties that can be found in the Local Region page
* **_[Global Region](https://github.com/JimiIT92/UniverseGuard2/wiki/Global-Region)_**: a Region that defines flags and properties for an entire dimension. If at a location there isn't a Local Region, than the GlobalRegion will handle events in that point. Currently you can't define a Global Region in game since they are auto-generated once the server starts

All Regions are cached when the server start, meaning that every change you made to the JSON file on the server won't be visible in game until a server restart. However you can force the apply of these changes using the **_[/rg reload](https://github.com/JimiIT92/UniverseGuard2/wiki/rg-reload)_** command

***
### PROPERTIES ###
Each Region, regardless of type, share some properties.
* **_id_**: the ID of this Region
* **_version_**: the version the Region has been created. Used fo updates
* **_type_**: the type of the Region
* **_name_**: the name of the Region. Used for the saved JSON file
* **_gamemode_**: the GameMode of the Region
* **_flags_**: the flags of the Region
* **_interacts_**: the interact flags of the Region
* **_vehicles_**: the vehicle flags of the Region
* **_explosions_**: the explosion flags of the Region
* **_mobs_**: the mob flags of the Region
* **_commands_**: the enabled or disabled commands of the Region
* **_excluded_blocks (1.12.2 only)**: the list of blocks wiche the result of the flag and/or the destroy flag will be inverted

You can see how to set these properties by looking at the [/rg flag](https://github.com/JimiIT92/UniverseGuard2/wiki/rg-flag) command page