Each mod should have a few standard files:

**mod_main.lua** is the main Lua script file of the mod. This is where you would define your custom assets or make alterations to existing game assets. New missions and world map sites need to be defined here. You can also import other Lua files, which is a handy way to organize larger mods.

**mod_info.lua** is a file generated and managed by the editor. It holds an unique identifier for your mod. You should not need to edit the file yourself.

**mod_data/** is a folder where all custom assets such as new levels, models, textures and particle systems go. The editor automatically creates a few subfolders for organizing your assets. You may create additional folders yourself if you like.

## Namespaces

Custom assets defined in mods should use a special namespace to avoid conflicts with other mods and built-in assets. For example, consider that two mods both define an object called "test_obj". When the object is used in scripts or placed in a level, the game would not know which of these two objects the name refers to. Therefore, asset names should be prefixed with an *unique namespace*. To make this easier to do (less typing) and less error prone build 1.1.7 adds support for a namespace system for mods.

The namespace of a mod should be the first thing in mod's mod_main.lua file. For example, the testmod in Github starts with:

```
namespace "ctrl_alt_ninja_testmod"
```

All asset names start with a special "$mod" symbol which will be automatically converted to the namespace name. For example,

```
def_object{
	name = "$mod.test_sphere",
	model = "mod_data/models/sphere.fbx",
}
```

When the mod is loaded into memory at startup, the name of the object will become "ctrl_alt_ninja_testmod". The "$mod" symbol works in level files, level scripts and other Lua files inside mods, as long as the namespace is defined in the mod_main.lua.

See the [testmod project](https://github.com/ctrlaltninja/testmod) for more examples.