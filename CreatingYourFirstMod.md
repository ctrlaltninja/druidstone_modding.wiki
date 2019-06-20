# Creating Your First Mod

This tutorial describes how to set up your first mod. You need the latest version of Druidstone with modding support (minimum version 1.1.8), [the official Druidstone asset pack](https://https://github.com/ctrlaltninja/druidstone_modding) and a text editor suitable for scripting such as [Notepad++](https://notepad-plus-plus.org/) or [Sublime Text](https://www.sublimetext.com/).

Launch the Druidstone Editor by starting the game and selecting Mods from the main menu. This will bring up the Mod Manager where you can see all installed mods and where you can enable/disable mods. Click on the Launch Editor button at the bottom of the dialog.

To create your first mod, select "Create New Mod" from the Mods menu at the top of the screen. You will be asked to provide a name for your mod. Leave the "Create Empty Level" checked. Click on Create button and your first mod be set up for you.

The mods will be stored in Documents/Ctrl Alt Ninja/Druidstone/mods folder, where Documents is your Windows documents folder. Browse to the folder and you should see the mod you just created there.

## Anatomy of a Druidstone mod

Each mod should have a few standard files:

**mod_main.lua** is the main Lua script file of the mod. This is where you would defined your custom assets or make alterations to existing game assets. New missions and world map sites need to be defined here. You can also import other Lua files, which is a handy way to organize larger mods.

**mod_info.lua** is a file generated and managed by the editor. It holds an unique identifier for your mod. You should not need to edit the file yourself.

**mod_data/** is a folder where all custom assets such as new levels, models, textures and particle systems go. The editor automatically creates a few subfolders for organizing your assets. You may create additional folders yourself if you like.

## Making a new level

The "Create New Mod" command that you used to set up the mod has also created a level for you, so you may start working on it right away. You should take a look at the tutorial videos (TODO: link to Juho's videos) to familiarize yourself with the UI of the editor. Try placing some assets to the level by selecting an asset in the Asset Browser and clicking on the map. After you are satisfied press F7 to play the level in the preview mode. You can come back to the editor anytime by pressing ESC.

## Create a new site on the world map

To complete the mod you need to add the level somewhere on the world map so that it can be played without the editor. Because multiple mods may add new missions and sites to the world map, it's not possible to edit the world map directly without conflicts. Therefore, adding new sites and making alterations to the world map need to be handled with a piece of Lua script.

To add a new site do the following:

1. Locate the world_map.level which is included in the official Druidstone asset pack and open it up in the editor by selecting "Open" from the File menu.

2. The sites are regular interactive objects on the world map. Place a new object, such as "map_egg" or "map_cave_entrance" to the world map. Hold down Ctrl for precise positioning. You probably want to use "Stick to Ground" or "Raycast Height" options so that the site is placed exactly on the ground.

3. After placing the site. Right-click on it and select "Copy Site to Clipboard" from the context menu. This will generate a piece of Lua script with the site's world position, rotation and scaling. The script will be copied to the clipboard.

4. Open up your mod's mod_main.lua file and paste the script there. The script adds a custom "on_enter_world_map" global hook, which spawns the site after the world map has been loaded by the game. In the hook you can also do other alterations to the world map.

5. Edit the site's name ui_name fields in mod_main.lua to your liking. The site's name should match with the site name in the mission definition, so that the game knows which sites each mission is linked to.

Remember to save you mod_main.lua file after doing the changes.

## Testing the level in game

To test the level in game, you should prepare a savegame which continues the game from the world map. Using this save you can always come back to the world map to test mods. The site you added in the previous step should now be visible in the world map. If not, restart the game, which will force reloading all mods. If you get any errors check your mod_main.lua for errors. Click on the site and the mission you just created should listed and available for playing.

This was a short introduction to modding Druidstone. With the Druidstone Editor and Lua scripting capabilities the possibilities are almost endless. Read the docs and join the discussions at the [Druidstone forums](https://forum.druidstone-game.com/) to get ideas what you can do.

## Advanced: Making room for new sites

Having a hard time finding room for a new site? No worries! It's also possible to make other alterations to the world map. One common use case is to remove trees to make room for a new site. To do this you should add a code like this to your "on_enter_world_map" hook:

```
local obj = find_obj_id(map, 11960)
if obj then destroy(obj) end
```

This will destroy an object with the specific ID 11960, which happens to be an ancient oak near the Sanctuary. You can check the IDs by loading the world map into editor and selecting an object. The ID of the object is displayed in the Object properties view.

**IMPORTANT:** it's absolutely necessary to check for the existence of the object before destroying it, as the same object may have been destroyed by another mod already! That's what the "if obj then" does in the script above.