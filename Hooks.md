# Hooks

## Global Hooks

TODO

## Level Hooks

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

TODO