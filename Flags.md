# Object Flags
| object flag                   | description                                                           
|-------------------------------|-----------------------------------------------------------------------
| F_ACTIVATED                   | Set when an interactive object like "lever" has been activated.       
| F_LOCKED                      | Set for locked doors.                                                 
| F_TEMPORARY                   | Do not persist the object instances in savegames, i.e. effects and such.
| F_FREE_TRANSFORM              | Allow object to break free from the grid layout. Blocking flags are ignored for free-transformed objects.
| F_BLOCK_WALKING               | Block walking.
| F_BLOCK_FLYING                | Block flying.
| F_BLOCK_MOVE                  | Block walking and flying.
| F_BLOCK_SIGHT                 | Block line of sight.
| F_BLOCK_AI                    | Block AI controlled creatures.
| F_BLOCK_SUMMON                | Block summoning on the square.
| F_BLOCK_HERO                  | Block heroes.
| F_BLOCK_ALL                   | All of the block flags above.
| F_BLOCK_CORRUPTION            | Makes the AI avoid the square.
| F_IGNORE_HEIGHT               | Ignore heightmap when spawning the object.
| F_SEEN_BY_RAYS                | Make mouse rays hit the object. Set this on for objects that you can click. E.g. interactive objects, floors for moving etc.
| F_HIT_BOUNDING_BOX            | Make mouse rays hit the bounding instead of the geometry.
| F_INTERACTIVE                 | Make object interactive.
| F_INTERACT_THROUGH_EDGES      | The object can be interacted with through edge blockers.
| F_INTERACT_ACTION             | Interacting with the object requires an action point (e.g. levers)
| F_DISABLED                    | Disable object. Disabled objects are pretty much ignored for all purposes except rendering.
| F_HARD_BLOCKER                | Prevent diagonal movement through the square occupied by the object. Does not apply for free-transformed objects.
| F_PLACE_EDGE_BLOCKER          | Block the edge of the square occupied by the object. Typically combined with `snap_to = "edge"`.
| F_PLACE_CORNER_BLOCKER        | Block the corner of the square occupied by the object. Typically combined with `snap_to = "vertex"`.
| F_HIDE_CLOSEUP                | The object is hidden during close-up camera if it is located between the camera and the heroes.
| F_SECRET                      | The object is a secret, i.e. no tooltips etc. are shown for it.
| F_NO_REDIRECT                 | Do not redirect to higher priority (i.e. interactive) objects when picking targets with mouse and ray casting.
| F_SPAWNER_EXACT_LOCATION      | Spawner only spawns in it's own square. If the square is blocked, nothing is spawned.
| F_SPAWNER_SILENT              | Disable default spawn sounds when spawning.
| F_NO_SILHOUETTE               | Do not draw mesh outlines for the object when obstructed / hovered / in tactical mode.
| F_NO_REFLECTION               | Optimization: do not render the object when rendering the reflection plane.
| F_BLOCK_HAZARD                | The object is hazardous and AI should avoid it if possible. E.g. caltrops.

# Mob Flags
| mob flag                      | description
|-------------------------------|------------
| MF_IMMUNE_GOLDSMITH_APRON     | mob already attacked a hero with goldsmith's apron so don't drop more gold
| MF_IMMUNE_OPPORTUNITY_ATTACK  | mob is immune to opportunity attacks
| MF_IMMOVABLE                  | mob is immune to teleporting, pushing, pulling and any other force movement
| MF_IMMUNE_STEAL               | mob has no money to steal, see use_mug()
| MF_IMMUNE_MIND_CONTROL        |
| MF_NEUTRAL                    | mob belongs to neutral faction, i.e. it attacks nobody and nobody attacks it
| MF_ALLY                       | mob is hero's ally and enemy to other mobs
| MF_TALK                       | displays talk icon over creatures head
| MF_ALT_TALK                   | use alternative talk script
| MF_OPPORTUNITY_ATTACKED       | mob has already performed an opportunity attack this turn
| MF_NO_MELEE                   | mob with this flag won't do melee attacks
| MF_FLYING                     | mob flies in the air and can cross certain obstacles such as pits.
| MF_GUEST_STAR                 | the mob has joined the party as a temporary guest star: can't open inventory, destroyed on death, etc.
| MF_HIDE_HP                    | don't show how many HP the mob has left when hovering over with the mouse
| MF_REACH                      | mob has reach attack
| MF_UNDEAD                     | mob is an undead and can be e.g. bashed
| MF_LEAVE_CORPSE               | leave corpse on ground, instead of disappering on death (requires die animation)
| MF_NO_REACHABLE_DILATE        | hack for disabling dilation of reachable squares under cell doors
| MF_ILLITERATE                 | can't use spellbooks
| MF_EXCLAMATION                | displays an exclamation icon over the mob
| MF_COUNTERSPELL               | counter offensive spells by casting same spell on original target
| MF_COUNTER_ATTACK             | counters melee attacks by attacking back
| MF_ABSORB_MAGIC               | for book mimics: damage from spells heal the mob
| MF_AMPHIBIOUS                 | mob can move freely in water
| MF_STEALTHY                   | covers apply for attacks against a stealthy mob
| MF_NO_LOOT                    | do not drop loot when destroyed
| MF_IMMUNE_CORRUPTION          | the mob can pass through corruption tiles suffering damage
| MF_DAZE_AFTER_SLEEP           | when the creatures wakes up from sleep it's dazed for 1 round
| MF_CANT_INTERACT              | for summoned shidos, prevent them from using interactive objects
| MF_GUARD_ATTACKED             | mob has already performed its guarding attack

# Item Flags
| item flag             | description
|-----------------------|------------
| IF_CONSUMABLE         | spend the item from inventory when it is used
| IF_ACTION             | spend an action point when the item is used
| IF_END_TURN           | using this item costs all remaining action and movement points
| IF_FOCUSABLE          |
| IF_SPELL              | the ability is a spell (for suffocate, steal spell and dead_magic_zone achievement)
| IF_OFFENSIVE          | performing this action ends invisibility
| IF_NO_ALLY_CONFIRM    | do not ask for confirmation when targeting an offensive action to a friendly
| IF_PRIMARY_ATTACK     | show the damage & range of this item/ability in tooltips
| IF_HIDDEN             | don't show this item/ability in training, merchant and inventory dialogs
| IF_TEMPORARY          | temporary items are removed from inventory at the end of mission
| IF_ARTIFACT           | this flag is an artifact ;)
| IF_UNDOABLE           |
| IF_BASIC_ATTACK       | basic attack ability that can be used when stunned
| IF_LIGHT_WEAPON       | this is currently unused
| IF_HEAVY_WEAPON       | only Leonhard can use heavy weapons
| IF_BOW                | only Aava can use bows
| IF_STAFF              | only Oiko can use staffs
| IF_SPEAR              | combat training does not apply to spears
| IF_LEFT_HAND_WEAPON   | attach the weapon to left hand (for bows)
| IF_TWO_HANDED_WEAPON  | equipping a two-handed weapon needs two weapon slots
| IF_LIGHT_ARMOR        | this is currently unused
| IF_HEAVY_ARMOR        | this is currently unused
| IF_MAGE_ARMOR         |
| IF_NINJA_ARMOR        |
| IF_CAP_BITS           | IF_LIGHT_WEAPON + IF_HEAVY_WEAPON + IF_BOW + IF_STAFF + IF_MAGE_ARMOR + IF_NINJA_ARMOR

# Target Flags
| target flag                   | description                   |
|-------------------------------|-------------------------------|
| TARGET_MOB                    | target square must contain a mob
| TARGET_THING                  | target can be a thing such as a forest willow
| TARGET_LOS_FROM_MOB           | target must be in line of sight
| TARGET_LOS_FROM_ORIGIN        | there must be a line of sight between target and origin (optional params of choose_target)
| TARGET_UNBLOCKED              | target square must not contain any blocking objects (regardless of the subject)
| TARGET_UNBLOCKED_FOR_MOVE     | target square must not contain objects that block the subject from moving to the square either by walking or flying
| TARGET_UNBLOCKED_FOR_FLYING   | target square must not contain objects that block flying
| TARGET_UNBLOCKED_FOR_SUMMON   | target square must not contain objects that prevent summoning (e.g. exits)
| TARGET_IGNORE_MOBS            | ignore mobs for line of fire (TARGET_LOS_FROM_MOB) and blocked (TARGET_UNBLOCKED) checks
| TARGET_PATH                   | requires a walkable path from origin to target
| TARGET_PATH_IGNORE_ENEMIES    | do not take enemies into account when checking for walkable path from origin to target
| TARGET_IGNORE_MOVE_COSTS      | shifting, ignore move costs
| TARGET_MIN_DIST_1             | requires that target is at least one square away from origin
| TARGET_MIN_DIST_2             | requires that target is at least two squares away from origin
| TARGET_COLOR_MOVE             | use movement color scheme
| TARGET_KNOCKED_OUT            | allow targeting knocked out heroes
| TARGET_MELEE                  | the target cell needs to be targettable by a melee attack
| TARGET_TRAJECTORY             | draw trajectory line when targetting
| TARGET_DRAW                   | target must be an object that can be targeted with draw
| TARGET_OPPORTUNITY_ATTACKS    | visualize opportunity attacks, works only with TARGET_PATH
| TARGET_SELF                   | allow targetting self
| TARGET_NO_DIALOG              | don't show the dialog with item description
| TARGET_NO_STACKING            | don't allow targetting squares with map markers
| TARGET_MOVABLE                | the target must be movable, ie. must not have MF_IMMOVABLE
| TARGET_AOE_IGNORE_ALLIES      | don't target allies with aoe
| TARGET_SEPARATE               | for choose_multiple_targets(), don't allow targeting the same mob more than once
| TARGET_PULL                   | show pull visualization
| TARGET_NO_CACHING             | don't cache affected cells but call iterator each frame
| TARGET_IGNORE_LAST_MOVE_COST  | ignore move cost for the last step of the path
| TARGET_IGNORE_PHASED_OUT      | allow targeting phased out mobs
| TARGET_ALWAYS_DRAW_AOE        | always draw affected area if when the target is invalid (for chain lightning)

# Even More Target Flags
Set through option.flags2 parameter of *choose_target* and *choose_multiple_targets*.
| target flag 2                 | description                                   |
|-------------------------------|-----------------------------------------------|
| TARGET2_NO_MULTIPLE_MARKERS   | don't add markers in squares that already have markers
| TARGET2_DONT_PLACE_MARKER     | don't add map marker to selected square
| TARGET2_DISABLE_BUTTON        | disable "Attack" button in the use item dialog

# Damage Flags
| damage flag           | description                   |
|-----------------------|-------------------------------|
| DF_CRITICAL           | Not in use.
| DF_DELAY_DEATH        | don't kill mobs immediately, instead add killed mobs into queue for mass kill effects
| DF_TIMESTAMP          | check mob timestamp (filters duplicates when AoEs target large mobs)
| DF_NO_LOOT            | no loot given if the target dies (e.g. AI destroys forest willows)
| DF_NO_DAMAGE_SOUND    | don't play an object specific sound when hit
| DF_NO_HIT_ANIM        | do not play hit anims for the target
| DF_NO_DIE_ANIM        | do not play damage anims for the target
| DF_NO_DAMAGE_TEXT     | do not show damage text
| DF_NO_HIT_EFFECT      |
| DF_NO_DEATH_EFFECT    |
| DF_RANGED             | attack type 'ranged' (bow, throwing knives, etc.), attack type is 'melee' if DF_RANGED or DF_MAGIC is not set
| DF_MAGIC              | attack type 'magic' (fire, ice, etc.)
| DF_PIERCE_ARMOR       | damage pierces through armor and protect spell (but not full protect!)
| DF_INFLICT_ALWAYS     | inflict condition even if the attack did not deal any damage (for centipede poison attack)
| DF_NO_DELAY_MELEE     | don't delay in melee_attack()
| DF_KNOCKBACK          | knockback the target after hit
| DF_LAVA               | damage comes from falling into lava pit
| DF_NO_SPAWN_ON_DEATH  | do not spawn corpses etc.
| DF_SWEEP              | attack mobs on the left and right side of the target
| DF_EXTRA_POISON_DAMAGE| target suffers 1 extra damage if it's poisoned (for venom edge)

# Damage Types
| damage type           |
|-----------------------|
| DT_PHYSICAL           |
| DT_FIRE               |
| DT_LIGHTNING          |
| DT_COLD               |
| DT_ACID               |
| DT_WATER              |
| DT_CURE               |

# A* Flags
| A* flag                               | description
|---------------------------------------|------------
| ASTAR_ADJACENT                        | find path to adjacent cell of target
| ASTAR_PARTIAL                         | return partial (shortest) path if path to target could not be found
| ASTAR_DISTANCE                        | return only the distance to target instead of path. This is a bit dangerous, as it returns the number of steps instead of the number of moves the path takes.
| ASTAR_IGNORE_TARGET                   | ignore blocked status of target cell
| ASTAR_IGNORE_ALLIES                   | find paths through allies
| ASTAR_IGNORE_ENEMIES                  | find paths through enemies
| ASTAR_IGNORE_NEUTRALS                 | find paths through netrals
| ASTAR_IGNORE_AI_DESTROYABLES          | find paths through destroyable objects (with a higher cost, though)
| ASTAR_IGNORE_MOVE_COSTS               | ignore terrain move costs
| ASTAR_IGNORE_INTERACT_THROUGH_EDGES   | this is used by find_path_for_hero - choose target should never (?) allow going through edges
| ASTAR_IGNORE_MOBS                     | ASTAR_IGNORE_ALLIES & ASTAR_IGNORE_ENEMIES flags require a mob to be passed in to find_path(), this one works without a mob
| ASTAR_IGNORE_THINGS                   |
| ASTAR_IGNORE_HAZARDS                  |
| ASTAR_BLOCK_UNEXPLORED                | treat squares that do not have CF_KNOWN flag set as blockers
| ASTAR_REVERSE                         | return the path reversed
| ASTAR_AVOID_OPPORTUNITY_ATTACKS       |
| ASTAR_IGNORE_LAST_MOVE_COST           |
| ASTAR_AVOID_DANGER                    | avoid cells marker with CF_DANGER

# Move Flags
-- flags for push_mob() and update_mob_movement()
| move flag                     | description
|-------------------------------|------------
| MOVE_IGNORE_BLOCKING          | ignores all blocking when moving
| MOVE_STARTING                 | move is just starting; use start animations if available
| MOVE_ENDING                   | move is ending; do not allow overshooting and make it possible to detect whether mob is still going to move
| MOVE_SILENT                   |
| MOVE_NO_OPPORTUNITY_ATTACKS   | do not provoke opportunity attacks when moving
| MOVE_NO_GUARDING              | do not provoke guarding when moving
| MOVE_SLIDE                    | don't play movement animations, just slide the mob to place (for knockback etc.)
| MOVE_WALK                     | don't run, walk
| MOVE_KNOCKBACK                | knockbacking ignores pits, etc.
| MOVE_IGNORE_HAZARDS           | do not let hazards such as caltrops block the movement

# Ignore Flags
| ignore flag           | description
|-----------------------|------------
| IGNORE_MOBS_GOOD      | Ignore the mobs on the heroes' side.
| IGNORE_MOBS_EVIL      | Ignore the mobs on the enemies' side.
| IGNORE_MOBS_NEUTRAL   | Ignore neutral mobs.
| IGNORE_THINGS         | Ignore things, e.g. chests, exploding barrels, crates etc.
| IGNORE_MOVE_COSTS     | Ignore costs of moving.
| IGNORE_MOBS           | Ignore mobs.

# Flags for say_line
| say_line flag             | description
|---------------------------|------------
| SAY_LINE_NO_ARROW         | do not draw an arrow below or above the dialog
| SAY_LINE_NO_NAME          | do not draw the hero's name
| SAY_LINE_FLIP_X           | flip the dialog box horizontally
| SAY_LINE_FLIP_Y           | flip the dialog box vertically
| SAY_LINE_IMMEDIATE        | say the whole text immediately
| SAY_LINE_SAMPLE_HEAD      | samples head position on first frame and keeps the bubble there
| SAY_LINE_DISABLE_OPT1     | disable dialogue option 1
| SAY_LINE_DISABLE_OPT2     | disable dialogue option 2
| SAY_LINE_DISABLE_OPT3     | disable dialogue option 3
| SAY_LINE_DISABLE_OPT4     | disable dialogue option 4
| SAY_LINE_NO_FOCUS         | don't focus camera

# Flags for spawn
| spawn flag                    | Description
|-------------------------------|---------------------------------------------------------
| SPAWN_DONT_TRIGGER_ON_SPAWN   | don't trigger on_spawn callback when spawning the object
| SPAWN_DONT_SAMPLE_HEIGHT      | don't sample heightmap when determining the world space position for the object
| SPAWN_ATTACHMENT              | for weapons etc., don't generate id & add object to map
| SPAWN_SILENT                  | do not play spawn_sound when spawning

# Spawner Flags
| spawner flag                  | Description
|-------------------------------|-----------------------
| SPAWNER_FOCUS_CAMERA          | The camera is focused to each spawner in the spawn group.
| SPAWNER_DESTROY_SELF          | The spawner self-destructs after spawning.
| SPAWNER_NO_DELAY              | Don't delay after spawning.
| SPAWNER_NO_EFFECTS            | Don't use spawn effects.
| SPAWNER_NO_WAIT_SPAWNFX       | Don't block for the duration of the spawn FX.

# Conditions
TODO the location of this list is a bit awkward; what would be a better home for it?

| Condition id      |
|-------------------|
| C_POISON          |
| C_INVISIBILITY    |
| C_FREEZE          |
| C_BURN            |
| C_CHARGED         |
| C_PROTECT         |
| C_PROTECT_FULL    |
| C_SLEEP           |
| C_FOCUS           |
| C_CONFUSED        |
| C_SLOWED          |
| C_RALLIED         |
| C_GUARDING        |
| C_DODGING         |
| C_BLEEDING        |
| C_STUNNED         |
| C_ENRAGED         |
| C_PHASED_OUT      |
| C_GRADUAL_PETRIFY |
| C_PETRIFIED       |
| C_STRENGTHENED    |
| C_STOPPED         |
| C_DAZED           |
| C_WEAKENED        |
| C_POSSESSED       |
| C_SHIELDED        |
| C_REGENERATE      |
| C_DISEASED        |
| C_POWER_ATTACK    |
| C_CHARMED         |
| C_COMMANDED       |
| C_SUFFOCATING     |
| C_DEFENDED        |
| C_GUARDED         |
| C_IMMOBILIZED     |
| C_DEFENDING       |
| C_OILED           |
| C_LEECH_FOREST    |