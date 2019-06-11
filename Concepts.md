# Concepts

This document introduces the concepts you need to understand in order to create mods.

# Missions, levels and maps

TODO

## Level lifetime

TODO: intro, battle, outro, victory, victory dance dummies
TODO: battle phases

# Objects

TODO: arch objects, instances

## x, y and facing

Object's location on the map is determined by its x- and y-coordinates, and it's orientation by its facing:

    local x, y, facing = obj.x, obj.y, obj.facing
    set_facing(obj, add_dir45(facing, 1))   -- turn the object 45 degrees clockwise
    set_pos(obj, x + 1, y - 1)              -- move the object one square to "north-east"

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

## Mobs

TODO

## Things

TODO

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