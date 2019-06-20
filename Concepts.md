This document introduces the key concepts you need to understand in order to create mods.

# Missions, Levels and Maps
In Druidstone, players complete **missions**. Missions are defined with [def_mission](Functions#def_missiondef).
On the world map, missions are bound to **sites**, specific locations on the world map. Sites are defined with [def_site](Functions#def_sitedef).

A mission takes place on a **level**, which consists of

* level file with extension .level. This is a Lua script, which is loaded by the game when a mission is started. The level file contains instructions which objects need to be spawned, what map squares are blocked etc. Normally this file is authored with the Druidstone editor.

* level script file with extension .lua. This is a Lua script, which contains code to handle specific events that occur when the player is playing the mission.

* an optional heightmap. This defines how the ground is perturbed. Normally this file is authored with the Druidstone editor, specifically with the editor's heightmap tool.

When a level file is loaded, all the objects defined in it are spawned, event handlers are hooked in etc. All of this data is associated with a *map*. You can think of the level as a world blueprint, and the map an individual world built out of the blueprint.

## Map Lifetime

### Hooks
Before we can dive into the life and death of maps, we need to discuss hooks. Hooks are predefined extension points, where you can bind your custom code. Handlers for hooks are declared in level scripts.

There can be only one one handler for a specific event; registering a new hook will replace the old one.

TODO add an example of capturing the old hook and calling that from the new hook?

## Level hooks
Once the game loads a level successfully, the game starts calling the lifetime hooks from the level script. These are just plain old Lua functions with well-known names:

```lua
function on_init_map(map)
    -- called immediately after the level has been loaded and objects have been spawned
end

function on_battle_start(map)
    -- called when the battle is about to start, i.e. just before the heroes get their
    -- chance to act for the first time in the mission.
end
```

See the [Hooks](Hooks) document for a full list of level hooks.

### Map Initialization
When a mission is started, following things take place:

1. an empty map is created
1. level file is loaded
1. game spawns objects objects on the map and manipulates the map state based on instructions in the .level file
1. a location for heroes is found. Normally this is marked with `start_location` object, but if that is not found, a random spot is chosen. Then the enabled heroes are spawned there.
1. all mobs other than heroes are disabled with the F_DISABLED flag
1. map objects that are not enabled for current difficulty level are removed
1. the room with the heroes is revealed. **Levels must have rooms defined!** See the rooms with the layer tool in editor.
1. on_init_map is called from the level script. This allows you to specify custom initialization logic.

### Battle Mode
At this point, the map is ready for battle and the game enters so called battle mode:

1. on_battle_intro is called. This allows you to create a custom intro.
    - if the user presses ESC twice to skip the intro, on_skip_intro is called. The implementation should modify the map state to match the end result of the on_battle_intro callback.
1. on_battle_start is called. This is called even when intro was skipped.
1. unless the M_NONCOMBAT_ENCOUNTER flag has been turned on for the map, the battle is started. This means that game alternates between hero turn and enemy turn, and gives action and movement points to mobs:
    1. spawners are activated according to reinforcement schedule unless on_reinforce callback prevents it. See [Spawners and Reinforcements](Functions#spawners-and-reinforcements).
    1. on_battle_round is called.
    1. conditions are updated.
    1. each hero begins their round:
        1. regeneration etc. passives are updated.
        1. movement and action points are awarded.
        1. guarding ends.
        1. on_begin_battle_round is called.
    1. Hero turn until the player ends the turn or victory is achieved. on_idle is called on each frame when the game is idling.
    1. on_end_battle_round is called for each of the heroes.
    1. on_battle_enemy_phase is called.
    1. each AI controlled mob begins their turn one by one, see above.
    1. each AI controlled mob that can act activates:
        1. on_ai_begin_turn is called.
        1. mobs's AI routine is executed as long as the AI keeps doing something or max iteration count is exceeded.
        1. on_ai_end_turn is called.
        1. mob's remaining movement and action points are cleared.
    1. on_end_battle_round is called for each remaining AI controlled mob.

During the battle mode, the game calls on_draw_objectives check whether victory (or defeat) conditions have been reached. on_draw_objectives is called many times per frame, so keep it fast!

### Map Teardown
Once the victory or defeat conditions are met, following things take place:

1. on_battle_end is called.
1. if the battle ended in victory:
    1. victory: on_battle_victory is called. If the handler returns *true*, the standard group shot camera is skipped.
    1. victory: on_complete_mission is called for the current campaign.
    1. victory: outro is shown:
        * camera points at an object with script name `outro_camera` if it exists
        * on_init_outro is called. The purpose of this is to arrange the map before fading in: position heroes, spawn new mobs etc.
        * if the user presses ESC twice, on_skip_outro is called. The purpose of this is to make persistent changes that would happen during the outro, such as unlocking new heroes. Rarely needed.
        * on_battle_outro is called.
        * if the mission definition has next_mission defined, the next mission is started
        * otherwise the worldmap is shown

# Objects
Levels and maps are built from objects. Objects come in two main flavors: objects and moving objects aka mobs. Objects provide static gameplay and visual aspects of the game, and mobs can move, act etc. Objects are not fully static; they can have interactive aspects to them, e.g. levers, pressure plates...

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

## X, Y and Facing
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

## Object Hooks
Object hooks are called for each object during the lifetime of the object. Handlers for some typical hooks can be set from the editor, but some have to be set programmatically using the level hooks.

To set the hooks from the editor, select the object and see the **Hooks** submenu in **Object** panel. The available values listed in dropdown are populated from the level script, so save the level script and press CTRL+R in the editor to reload the level before trying to associate it with the object in question.

To add a handler for a hook programmatically, the code in the level script typically looks something like this:

```lua
function on_init_map(map)
    local knight = find_named_obj(map, "my_dark_knight")
    register_hook(knight, "on_game_loaded", "on_dark_knight_loaded")
end

function on_dark_knight_loaded(knight)
    -- called for a dark knight name "my_dark_knight" after a savegame has been loaded
end
```

See the [Hooks](Hooks) document for a full list of hooks.