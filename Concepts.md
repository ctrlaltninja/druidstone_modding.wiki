# Concepts

This document introduces the concepts you need to understand in order to create mods.

# Missions, levels and maps

TODO

## Level lifetime

TODO: intro, battle, outro, victory, victory dance dummies
TODO: battle phases

# Objects

Maps are built from objects. Objects come in two main flavors: objects and moving objects aka mobs. Objects provide static gameplay and visual aspects of the game, and mobs can move, act etc. Objects are not fully static; they can have interactive aspects to them, e.g. levers, pressure plates etc.

Objects are defined with def_object function. This defines the dungeon_pillar object that you see in all dungeons:
```lua
def_object{
    name = "dungeon_pillar",
    model = "data/models/dungeon_pillar_01.fbx",
    flags = F_IGNORE_HEIGHT + F_PLACE_CORNER_BLOCKER,
    tags = { "dungeon", "arken" },
    snap_to = "vertex",
}
```
This defines only the **architype** of the object; this makes the object visible in the editor's Asset Browser, and then you use the editor tools to create **instances** of the object. Architype provides the default properties for the object, but many of the properties can be modified for each instance separately.

Object definitions are covered in length in [Object Definitions](Object-Definitions).

## x, y and facing

Object's location on the map is determined by its x- and y-coordinates, and it's orientation by its facing:

```lua
local x, y, facing = obj.x, obj.y, obj.facing
set_facing(obj, add_dir45(facing, 1))   -- turn the object 45 degrees clockwise
set_pos(obj, x + 1, y - 1)              -- move the object one square to "north-east"
```

The facing can have following values:

| facing    | direction
|:---------:|:--------:
| 0         | N
| 1         | E
| 2         | S
| 3         | W
| 4         | NE
| 5         | SE
| 6         | SW
| 7         | NW

Objects can be broken free from the grid based placement in editor when translating with CTRL key held down. These objects have F_FREE_TRANSFORM flag set on, and they are usually used for visual aspects only. The game mechanics mostly ignore free transformed objects. For instance, free transformed dungeon_pillar do not actually block any mobs, so mobs will gladly walk through them.

Free transforms apply to x- and z-axis in world space. Grid locked objects can still have their y coordinate set freely. This creates a common issue when decorating levels with objects that have blocking behavior: e.g. placing dungeon_pillars high above the floor level still blocks mobs when the pillar is grid locked. This can be fixed in two ways:
* make the object freetransformed
* or remove the blocking flags from the object instance.

## Mobs

Mobs are a special case of objects. Mobs are given extra treatment by the game as long as they are not disabled with the F_DISABLED flag:
* mobs receive movement points on each round
* mobs receive action points on reach round
* mobs can be attacked
* mobs can be killed, i.e. they have HP
* mobs can have conditions
* the ai_routine of each mob is executed during the enemy phase

## Things

Things are a special case of mobs - they don't actually move and they don't a chance to act. But they can be attacked and destroyed. Things are used for implementing such objects as chests, crates, exploding barrels etc.

# Hooks

Hooks are predefined extension points, where you can bind your custom code. Handlers for hooks are declared in level scripts.

There can be only one one handler for a specific event; registering a new hook will replace the old one.

TODO add an example of capturing the old hook and calling that from the new hook?

## Level hooks

When the game starts a mission, the game loads the appropriate level file *foo.level* and the optional level script file *foo.lua*. Once the level is successfully loaded, the game starts calling the lifetime hooks from the level script. These are just plain old Lua functions with well-known names:

```
function on_init_map(map)
    -- called immediately after the level has been loaded and objects have been spawned
end

function on_battle_start(map)
    -- called when the battle is about to start, i.e. just before the heroes get their
    -- chance to act for the first time in the mission.
end
```

See the [Hooks](Hooks) document for a full list of level hooks.

## Object hooks

Object hooks are called for each object during the lifetime of the object. Handlers for some typical hooks can be set from the editor, but some have to be set programmatically using the level hooks.

To set the hooks from the editor, select the object and see the **Hooks** submenu in **Object** panel. The available values listed in dropdown are populated from the level script, so save the level script and press CTRL+R in the editor to reload the level before trying to associate it with the object in question.

To add a handler for a hook programmatically, the code in the level script typically looks something like this:

```
function on_init_map(map)
    local knight = find_named_obj(map, "my_dark_knight")
    register_hook(knight, "on_game_loaded", "on_dark_knight_loaded")
end

function on_dark_knight_loaded(knight)
    -- called for a dark knight name "my_dark_knight" after a savegame has been loaded
end
```

See the [Hooks](Hooks) document for a full list of hooks.