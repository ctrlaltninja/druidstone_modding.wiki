To complete a mod you need to add your missions somewhere on the world map so that they can be played without the editor. Because multiple mods may add new missions and sites to the world map, it's not possible to edit the world map directly without conflicts. Therefore, adding new sites and making alterations to the world map need to be handled with a piece of Lua script.

To add a new site do the following:

1. Locate the world_map.level which is included in the official Druidstone [asset pack](https://github.com/ctrlaltninja/druidstone_modding/tree/master/asset_pack) and open it up in the editor by selecting "Open" from the File menu.

2. The sites are regular interactive objects on the world map. Place a new object, such as "map_egg" or "map_cave_entrance" to the world map. Hold down Ctrl for precise positioning. You probably want to use "Stick to Ground" or "Raycast Height" options so that the site is placed exactly on the ground.

3. After placing the site. Right-click on it and select "Copy Site to Clipboard" from the context menu. This will generate a piece of Lua script with the site's world position, rotation and scaling. The script will be copied to the clipboard.

4. Open up your mod's mod_main.lua file and paste the script there. The script adds a custom "on_enter_world_map" global hook, which spawns the site after the world map has been loaded by the game. In the hook you can also do other alterations to the world map.

5. Edit the site's name ui_name fields in mod_main.lua to your liking. The site's name should match with the site name in the mission definition, so that the game knows which sites each mission is linked to.

Remember to save you mod_main.lua file after doing the changes.

## Making room for new sites

It's also possible to make other alterations to the world map. One common use case is to remove trees to make room for a new site. To do this you should add a code like this to your "on_enter_world_map" hook:

```
local obj = find_obj_id(map, 11960)
if obj then destroy(obj) end
```

This will destroy an object with the specific ID 11960, which happens to be an ancient oak near the Sanctuary. You can check the IDs by loading the world map into editor and selecting an object. The ID of the object is displayed in the Object properties view.

**IMPORTANT:** it's absolutely necessary to check for the existence of the object before destroying it, as the same object may have been destroyed by another mod already! That's what the "if obj then" does in the script above.