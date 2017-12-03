With version 2 of Universe Guard, Region format has changed. This means that all the Regions created before no longer works and will cause errors and crash. For this reason a conversion process has been introduced, so you can use the new plugin while keeping the old Regions. To convert old Regions you must follow these steps:

***
* Create a folder in **`config/universeguard/`** called **old**
* In this folder put all the regions as they were stored previously, so Global Regions will be in the **globals** folder and Local Regions will be in the **regions** folder. If you have done all correctly you should have the two subfolders in the **old** folder.
* Restart the server. Next time you will launch the server, the plugin will detect the old Regions and will convert them to the new ones. Once is done you can delete the **old** folder and all its content.


***

Due to changes to how players, mobs and commands are saved, the new Regions will **NOT** keep these things, meaning that you have to readd members to the Region if it has. All other things, like locations, priority, gamemode and flags will be kept as well