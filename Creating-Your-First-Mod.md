This tutorial describes how to set up your first mod. You need the latest version of Druidstone with modding support (minimum version 1.1.8), [the official Druidstone asset pack](https://https://github.com/ctrlaltninja/druidstone_modding) and a text editor suitable for scripting such as [Notepad++](https://notepad-plus-plus.org/) or [Sublime Text](https://www.sublimetext.com/).

Launch the Druidstone Editor by starting the game and selecting Mods from the main menu. This will bring up the Mod Manager where you can see all installed mods and where you can enable/disable mods. Click on the Launch Editor button at the bottom of the dialog.

To create your first mod, select "Create New Mod" from the Mods menu at the top of the screen. You will be asked to provide a name for your mod. Leave the "Create Empty Level" checked. Click on Create button and your first mod be set up for you.

The mods will be stored in Documents/Ctrl Alt Ninja/Druidstone/mods folder, where Documents is your Windows documents folder. Browse to the folder and you should see the mod you just created there.

## Anatomy of a Druidstone mod

Each mod should have a few standard files:

**mod_main.lua** is the main Lua script file of the mod. This is where you would define your custom assets or make alterations to existing game assets. New missions and world map sites need to be defined here. You can also import other Lua files, which is a handy way to organize larger mods.

**mod_info.lua** is a file generated and managed by the editor. It holds an unique identifier for your mod. You should not need to edit the file yourself.

**mod_data/** is a folder where all custom assets such as new levels, models, textures and particle systems go. The editor automatically creates a few subfolders for organizing your assets. You may create additional folders yourself if you like.

## Making a new level

The "Create New Mod" command that you used to set up the mod has also created a level for you, so you may start working on it right away. You should take a look at the tutorial videos (TODO: link to Juho's videos) to familiarize yourself with the UI of the editor. Try placing some assets to the level by selecting an asset in the Asset Browser and clicking on the map. After you are satisfied press F7 to play the level in the preview mode. You can come back to the editor anytime by pressing ESC.

## Testing the level in game

To test the level in game, you should prepare a savegame which continues the game from the world map. Using this save you can always come back to the world map to test mods. By default a newly created mod will add a new site to the world map with a single mission. The new site should now be visible in the world map. If not, restart the game, which will force reloading all mods. If you get any errors check your mod_main.lua for errors. Click on the site and the mission you just created should listed and available for playing.

This was a short introduction to modding Druidstone. With the Druidstone Editor and Lua scripting capabilities the possibilities are almost endless. Read the docs and join the discussions at the [Druidstone forums](https://forum.druidstone-game.com/) to get ideas what you can do.

## What can mods do?

Here are some ideas what can be done with mods:

* Create new missions

* Create new and modified versions of monsters with custom abilities and AI

* New ability cards and items such as weapons, armor and accessories

* Modify the world map

* Modify and override any existing base-game assets

* Tell your own stories by creating new scripted scenes with heroes and enemies moving around and talking

* With over 1000 user-callable Lua functions available, the possibilities are almost endless!
