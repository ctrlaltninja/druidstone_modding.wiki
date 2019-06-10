# Hooks

## Global Hooks

Use `register_global_hook(event, func)` to hook into these.

### on_complete_mission(mission_name)
Called after completing a mission.

### on_enter_world_map(map)
Called every time the world map is entered. Make modifications to the world map here.
TODO document how

## Level Hooks

To hook into these, define a function in the level script with a matching name and signature.

### on_init_map(map)

Called after the map has been loaded, but before the battle starts.

### on_draw_objectives(map, ctx)

To set objectives and rewards for your mission, you can call the methods defined on the *ctx* object.

Most methods have a rewards parameter, which is just a plain string, where each character gives a specific reward:

| Character | Reward                 |
|----------:|------------------------|
| G         | 50 gold                |
| I         | Unlock Steelface items |
| P         | Power gem              |
| X         | 50 XP                  |

E.g. "XXP" grants 100 XP and one power gem.

Some methods have a status parameter, which can have the following values:

| status    | Meaning                           |
|-----------|-----------------------------------|
| nil       | The objective is undecided yet.   |
| true      | The objective has been completed. |
| false     | The objective has failed. For a primary objective, this fails the mission immediately. |

The *ctx* object has the following methods defined on it:

- ctx.objective(id, description, status, rewards)

  Define a primary objective for the mission. 

- ctx.bonus_objective(id, description, status, rewards)

- ctx.info(text)

  Give additional information about an objective.

- ctx.objective_defeat_enemies(rewards)

  Convenience method for creating an objective: "Defeat the enemies"

- ctx.bonus_objective_chests([rewards])

  Convenience method for creating a bonus objective: "Open all chests (x/y)"

- ctx.bonus_objective_loot_box(rewards)

  Convenience method for creating a bonus objective: "Collect Steelface's Crate"

- ctx.bonus_objective_no_knock_outs(rewards)

  Convenience method for creating a bonus objective: "Complete the mission without knock-outs"

### on_battle_round(map, round)					
Called at the start of every battle round.

### on_battle_start(map)							
Called at the start of the battle.

### on_battle_end(map, status)						
Called after battle ends. Status is either `"victory"` or `"defeat"`.

### on_battle_intro(map)							
Called just before the battle starts. Place your intro cinematic here.

### on_skip_intro(map)
Called when the player skips intro by pressing <ESC> twice. The purpose of the hook is to force the objects on the map (music, static objects, mobs, heroes etc.) into the same state as they are after the intro, without triggering the side-effects of the intro.

### on_battle_outro(map)							
Called after victory dance. Place your outro cinematic here.

### on_skip_outro(map)
Called when the player skips the outro by pressing <ESC> twice. The purpose of the hook is to drive the persistent game state into the same as it would be without skipping the outro. Rarely needed.

### on_battle_victory(map, ctx)						
Called when the victory dance begins. Can be used to customize animations etc. Return *true* to prevent the built-in group shot from being shown.

### on_battle_enemy_phase(map)						
Called at the start of the enemy phase.

### on_draw_gui(map)								
Called when GUI is rendered during battle. Can be used to draw additional GUI elements.

### on_draw_gui_always(map)							
Called when GUI is rendered.

### on_draw_hazard(map, ctx)
Draw an optional hazard GUI on screen. E.g freezing, detonation etc.

*ctx* object has the following methods defined on it:
- title(text, [gui_element_name])
- text(text, [color], [font])

### on_game_loaded(map)
Called after savegame has been loaded, but before object specific hooks are called.

### on_update_frame(map)
Called each frame, before the frame is rendered.

### on_reinforce(map, spawn_group_index)
Called at the start of round when reinforcing, can be used to implement custom spawning.

### on_reveal_room(map, room_number)
Called when a room is revealed.

### on_idle(map)
Called every frame when the game is idleing on heroes' turn. Can be used to trigger events.

### on_use_item(mob, item_name, target_x, target_y)
Called when a mob uses an item, can be used to override items in missions. Return *true* if the event was processed

## Object Hooks

To hook into these, define the handler function in the level script and then either use the editor or call `register_hook(obj, hook_name, handler_func_name)` from a level script hook.

### on_activate_trigger(obj)
Called when a trigger is activated, e.g. a pressure plate goes down.

### on_deactivate_trigger(obj)
Called when a trigger is deactivated, e.g a pressure plate goes up.

### on_enter_trigger(mob, trigger)
Called when a mob enters a trigger.

### on_exit_trigger(mob, trigger)
Called when a mob exits a trigger.

### on_toggle_lever(mob, obj, activated)
Called when a lever is used by a mob.

### on_open_chest(mob, chest)
Called when a chest is opened. Can be used to implement custom chest contents. Return *true* to cancel normal loot.

TODO document how to specify chest content

### on_ai_begin_turn(mob)
Called before AI activates a mob.

### on_ai_end_turn(mob)
Called after AI has finished activating a mob.

### on_attack_hit(attacker, target, dmg, dmg_flags)
Called after resolving a melee/ranged attack. Not called if the target died.

### on_attempt_move_to(mob, obj, dir)
Called before mob tries to move to a space occupied by an object. The callback may return false to cancel the move.

### on_begin_battle_round(mob, round)
Called at the start of each battle round for each mob.

### on_click(mob, target, x, y)
Called when an object is clicked. Return *true* to indicate that the click was intercepted.

### on_damage(mob, damage, damage_type, flags, source)
Called when a mob suffers damage. Special return values:

| value  | description              |
|--------|--------------------------|
| false  | skip rest of damage tile |
| number | override damage amount   |

### on_post_damage(mob, damage, damage_type, flags, source)
Called after a mob has suffered damage, source is the mob who caused the damage - may be nil if unknown.

### on_destroy(obj)
Called when the object is destroyed, before its components are destroyed.

### on_post_destroy(obj, map, x, y)
Called after the object has been destroyed.

### on_kill_mob(mob)
Called when a mob is killed, registering this hooks prevents the destruction of the mob. Call kill_mob(mob) to kill the mob for good.

### on_heal(mob, amount)
Called when mob has been healed. Amount is number of hitpoints or "all".

### on_end_battle_round(mob, round)
Called at the end of each battle round for each mob.

### on_escape_from_battle(mob)
Called when a hero escapes the map through the entrance.

### on_game_loaded(obj)
Called for every map object after loading a savegame.

### on_init(obj)
Called for every map object after loading a level.

### on_interact(mob, obj, dir)
Called when a hero interacts with an object.

### on_ripple(mob)
Called when water is perturbed. Return size, amplitude or nil.

### on_revive(mob)
Called after a mob has been revived.

### on_tooltip(obj, ctx)
Called when an object is hovered.

The *ctx* object has methods the hook can use:
- title(text)
- bullet_text(text)
- lore_text(text)

### on_anim_event(obj, event_name)
Called when an animation event is triggered.

### on_anim_finished(obj, anim_state_name)
Called when an animation is played to the end.