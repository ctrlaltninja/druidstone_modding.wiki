## Introduction

You can declare new object archetypes with def_object:

    def_object {
	    name = "my_mod.monastery_distillery",
	    model = "my_mod/models/monastery_distillery.fbx",
	    flags = F_BLOCK_ALL,
	    tags = { "my_mod", "monastery" },
    }

Once declared, the object archetypes show up in editor's Asset Browser. From scripts, instances can be  spawned with *spawn* function:

    function on_init_map(map)
        local x, y, facing = 10, 12, 0
        local distillery = spawn("my_mod.monastery_distillery", map, x, y, facing)
        -- do something with the distillery...
    end

If you have a reference to an object instance, the archetype can be accessed through it's *arch* property.

    function on_battle_start(map)
        for _,obj in all_map_objs(map) do
            if obj.arch.name == "my_mod.monastery_distillery" then
            -- do something with all the distilleries on the map...
            end
        end
    end

## General

### name (string)

A string that defines the technical name for the object shown in Asset Browser. This name is used when referring to the object archetype when spawning, finding objects etc. The UI name is derived from this by replacing _ underscores with spaces and title casing the result. If that does not produce acceptable results, the UI name can be overridden with *ui_name*.

TODO naming rules?

    def_object {
        name = "my_mod.my_asset",
        ...
    }

### ui_name (string, optional)

A string that defines an optional override for the UI name.

    def_object {
        name = "my_mod.my_asset",
        ui_name = "Asset of Mine.",
        ...
    }

### flags (integer, optional)

A number that dedines optional flags for the object.

    def_object {
        ...
        flags = F_BLOCK_MOVE + F_HIDE_CLOSEUP,
        ...
    }

Supported flags are:

| Flag                          | Description                                                           
|-------------------------------|-----------------------------------------------------------------------
| F_ACTIVATED					| Set when an interactive object like "lever" has been activated.       
| F_LOCKED				    	| Set for locked doors.                                                 
| F_TEMPORARY					| Do not persist the object instances in savegames, i.e. effects and such.
| F_FREE_TRANSFORM		    	| Allow object to break free from the grid layout. Blocking flags are ignored for free-transformed objects.
| F_BLOCK_WALKING				| Block walking.
| F_BLOCK_FLYING				| Block flying.
| F_BLOCK_MOVE			    	| Block walking and flying.
| F_BLOCK_SIGHT				    | Block line of sight.
| F_BLOCK_AI					| Block AI controlled creatures.
| F_BLOCK_SUMMON				| Block summoning on the square.
| F_BLOCK_HERO			    	| Block heroes.
| F_BLOCK_ALL					| All of the block flags above.
| F_BLOCK_CORRUPTION			| Makes the AI avoid the square.
| F_IGNORE_HEIGHT				| Ignore heigth map when spawning the object.
| F_SEEN_BY_RAYS				| Make mouse rays hit the object. Set this on for objects that you can click. E.g. interactive objects, floors for moving etc.
| F_HIT_BOUNDING_BOX			| Make mouse rays hit the bounding instead of the geometry.
| F_INTERACTIVE				    | Make object interactive.
| F_INTERACT_THROUGH_EDGES	    | The object can be interacted with through edge blockers.
| F_INTERACT_ACTION			    | Interacting with the object requires an action point (e.g. levers)
| F_DISABLED					| Disable object. Disabled objects are pretty much ignored for all purposes except rendering.
| F_HARD_BLOCKER				| Prevent diagonal movement through the square occupied by the object. Does not apply for free-transformed objects.
| F_PLACE_EDGE_BLOCKER		    | Block the edge of the square occupied by the object. Typically combined with `snap_to = "edge"`.
| F_PLACE_CORNER_BLOCKER		| Block the corner of the square occupied by the object. Typically combined with `snap_to = "vertex"`.
| F_HIDE_CLOSEUP				| The object is hidden during close-up camera if it is located between the camera and the heroes.
| F_SECRET					    | The object is a secret, i.e. no tooltips etc. are shown for it.
| F_NO_REDIRECT				    | Do not redirect to higher priority (i.e. interactive) objects when picking targets with mouse and ray casting.
| F_SPAWNER_EXACT_LOCATION	    | Spawner only spawns in it's own square. If the square is blocked, nothing is spawned.
| F_SPAWNER_SILENT			    | Disable default spawn sounds when spawning.
| F_NO_SILHOUETTE				| Do not draw mesh outlines for the object when obstructed / hovered / in tactical mode.
| F_NO_REFLECTION				| Optimization: do not render the object when rendering the reflection plane.
| F_BLOCK_HAZARD				| The object is hazardous and AI should avoid it if possible. E.g. caltrops.

### width (integer, optional)

A number that defines the width (i.e. number of squares occupied on the map's x-axis) of the object in squares. Defaults to 1.

For mobs, the *width* and *height* must be equal.

### height (integer, optional)

A number that defines the height (i.e. number of squares occupied on the map's y-axis) of the object in squares. Defaults to 1.

For mobs, the *width* and *height* must be equal.

    def_object{
        ...
        width = 2,
        height = 1,
        ...
    }

### tags (string array, optional)

An array of strings that defines the Asset Browser categories for the object.

    def_object{
        ...
        tags = { "swamp", "rock" },
        ...
    }

### layer (string, optional)

An optional string that defines the layer of the object. Mostly used by editor tools for determining whether to replace existing objects in a square when a new object is placed, but `"floor"` and `"grass"` layer objects get special treatment when picking with mouse.

Layers used by built-in assets: `"ceiling"`, `"dungeon_clutter"`, `"floor"`, `"grass"`, `"liquid"`, `"plant"`, `"tree"`, `"wall"`, `"whitebox"`

### snap_to (string, optional)

An optional string that defines how to position the object within a square.

| snap_to         | Description
|-----------------|---------------------------------------
| "center", nil   | Default: snap to center of the square.
| "vertex"        | Snap to the corner of the square. The corner is determined by the facing of the object.
| "edge"          | Snap to the edge of the square. The edge is determined by the facing of the object.

    def_object{
        name = "dungeon_pillar",
        flags = F_IGNORE_HEIGHT + F_PLACE_CORNER_BLOCKER,
        snap_to = "vertex",
        ...
    }

**Warning!** Using F_PLACE_CORNER_BLOCKER in combination with *F_FREE_TRANSFORM*, i.e. objects not locked to grid, can cause unpredictable results. So either declare separate objects for gameplay and decorative purposes, or remember to clear F_PLACE_CORNER_BLOCKER afterwards.

### fog_tile (special, optional)

Defines the pattern the object creates when updating the fog of war. It can be either an integer or an array of integers. In case of just a single integer, the only option is used when updating the fog. In case of multiple values, object's facing + 1 is used as index to the table. See facing from [Concepts](Concepts).

| fog_tile              | Description           
|-----------------------|------------
| FOG_DOOR_NS		    | North or south facing door
| FOG_DOOR_EW		    | East or west facing door
| FOG_SECRET_DOOR_NS    | North or south facing secret door
| FOG_SECRET_DOOR_EW    | East or west facing secret door
| FOG_SOFT		        | Trees, rocks etc.
| FOG_WALL		        | Hard objects such as walls covering the whole square.

    def_object{
        name = "castle_ceiling",
        fog_tile = FOG_WALL,
        flags = F_BLOCK_ALL,
        ...
    }

    def_object{
	    name = "dungeon_door",
        fog_tile = { FOG_DOOR_NS, FOG_DOOR_EW, FOG_DOOR_NS, FOG_DOOR_EW },
        ...
    }

### heightmap_sample_radius (float, optional)

An optional integer that defines the sampling radius in meters to use when placing the object on a heightmapped ground. If not defined, a single point at the center of the square is used.

    def_object {
        ...
        heightmap_sample_radius = 1.5,
        ...
    }

### capsule_height (float, optional)
TODO
### capsule_radius (float, optional)
TODO
### capsule_offset_x, capsule_offset_y, capsule_offset_z (float, optional)
TODO
### collider_size_x (float, optional)
TODO
### collider_size_y (float, optional)
TODO

## Model Component

### model
### model_position
### model_rotation
### model_scale
### model_bounds
### model_material
### model_material_overrides
### model_render_mode
### model_cast_shadow
### model_lod_distances
### model_clone_material

## Mob Component

### mob_description
### mob_hp
### mob_flags
### mob_armor
### mob_thing
### mob_xp
### mob_spawn_on_death
### mob_death_effect
### mob_hit_effect
### mob_hit_flash_intensity
### mob_damage
### mob_size
### immunities

## Platform Component

### platform_model
### always_draw_path_tile

## Animation Component

### anims
### anim_random_start_time
### anim_play_on_init

## Trail Component

### trail_type
### trail_max_segments
### trail_offset1
### trail_offset2
### trail_texture
### trail_color

## Projectile Component

### projectile_speed
### projectile_trajectory_height
### projectile_trajectory_target_exact
### projectile_rotate_x
### projectile_rotate_y
### projectile_hit_effect
### projectile_hit_callback

## Interaction

### interaction_type
### interaction_draw_outline
### interaction_tick_color
### on_interact
### on_game_loaded
### on_tooltip
### tooltip_priority
### trigger_flags
### on_pre_activate
### on_pre_deactivate

## Light Component

### light_type
### light_position
### light_rotation
### light_parent
### light_color
### light_color2
### light_color3
### light_intensity
### light_range
### light_flicker_frequency
### light_flicker_amplitude
### light_cast_shadow
### light_blur_shadow
### light_shadow_map_size
### light_shadow_distance_fade
### light_robust_shadow_map
### light_sun
### light_auto_destroy
### light_spot_angle
### receive_shadows
### light_fade_out
### light_fade_in

## Particle Component

### particle_system
### particle_parent
### particle_position
### particle_auto_destroy
### particle_warm_up
### particle_follow_camera
### particle_sort_offset

## Sounds

### footstep_sound
### spawn_sound

## Doors

### door_type
### door_open_offset
### door_open_sound

## Callbacks

### dynamic_geometry_func
### timer