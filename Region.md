A Region is an area of the world that has its own flags and its own properties. There are currently two types of Regions:
*  **_[Local Region](https://github.com/JimiIT92/UniverseGuard2/wiki/Local-Region)_**: a Region bounded between two points. Is essentially a rectangle with its own flags and its own properties. Since is limited it has some unique properties that can be found in the Local Region page
* **_[Global Region](https://github.com/JimiIT92/UniverseGuard2/wiki/Global-Region)_**: a Region that defines flags and properties for an entire dimension. If at a location there isn't a Local Region, than the GlobalRegion will handle events in that point. Currently you can't define a Global Region in game since they are auto-generated once the server starts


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

You can see how to set these properties by looking at the [/rg flag](https://github.com/JimiIT92/UniverseGuard2/wiki/rg-flag) command page