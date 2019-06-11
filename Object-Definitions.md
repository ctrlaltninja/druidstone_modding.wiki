## Introduction

You can declare new object archetypes with def_object:

    TODO

Once declared, the object archetypes show up in editor's Asset Browser. From scripts, instances can be  spawned with *spawn* function:

    TODO

If you have a reference to an object instance, the archetype can be accessed through it's *arch* property:

    TODO

## General

### name
### ui_name
### flags
### width
### height
### tags
### layer
### snap_to
### fog_tile
### heightmap_sample_radius
### capsule_height
### capsule_radius
### collider_size_x
### collider_size_y
### draw_spells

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