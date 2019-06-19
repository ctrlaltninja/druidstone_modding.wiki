# Editor keyboard shortcuts

## Global shortcuts

| Shortcut          | Description                                               |
|------------------:|-----------------------------------------------------------|
|R                  |Toggle editor on/off                                       |
|Alt+1              |Activate game camera                                       |
|Alt+2              |Activate top-down camera                                   |
|Alt+3              |Activate debug camera                                      |
|W,A,S,D            |Move debug camera                                          |
|Q,E                |Move debug camera up & down                                |
|P                  |Pick hovered object as new brush (see also heightmap tool) |
|T                  |Stick hovered object or selected objects to ground         |
|F1                 |Show/hide debug options                                    |
|F2                 |Show/hide postprocessing options                           |
|F3                 |Show/hide profiler                                         |
|F4                 |Show/hide render stats                                     |
|F7                 |Test the mission                                           |
|1                  |Translate selection                                        |
|2                  |Rotate selection                                           |
|3                  |Scale selection                                            |
|4                  |Heightmap tool                                             |
|5                  |Layer painting tool                                        |
|6                  |Dungeon wall tool                                          |
|Space              |End current tool and activate Select tool                  |
|Numpad 0           |Reset grid to zero level                                   |
|Numpad 8           |Move grid up by 0.5 units                                  |
|Numpad 2           |Move grid down by 0.5 units                                |
|Alt+F4             |Exit (without confirmation)                                |
|Ctrl+F             |Find asset/object                                          |
|Ctrl+Z             |Undo                                                       |
|Ctrl+Y             |Redo                                                       |
|Ctrl+N             |New level                                                  |
|Ctrl+O             |Open level                                                 |
|Ctrl+Shift+O       |Open transient level from disk                             |
|Ctrl+R             |Reload current level (refresh hooks)                       |
|Ctrl+L             |Open level's script file to Sublime                        |
|Ctrl+S             |Save level                                                 |
|Ctrl+Shift+S       |Save level as                                              |
|Ctrl+P             |Create new prefab                                          |
|Ctrl+W             |Close current level                                        |
|Ctrl+T             |Create thumbnail                                           |
|Escape             |Reset camera rotation                                      |


## Translate/rotate/scale tool

| Shortcut          | Description                                               |
|------------------:|-----------------------------------------------------------|
|Hold Ctrl          |Free transform                                             |

## Rotate tool

| Shortcut          | Description                                               |
|------------------:|-----------------------------------------------------------|
|Hold Shift         |Rotate around each object's local center                   |

## Add tool

Add tool can be activated by clicking on an asset in asset browser or pressing P when hovering over an object.

| Shortcut          | Description                                               |
|------------------:|-----------------------------------------------------------|
|Hold Ctrl          |Free transform                                             |
|Hold Alt           |Replace hovered object                                     |
|Shift+Mouse Wheel  |Rotate facing                                              |
|Ctrl+Mouse Wheel   |Rotate around Y axis in 10 degree increments               |
|Page up            |Increase placement offset by 0.5 units.                    |
|Page down          |Decrease placement offset by 0.5 units.                    |
|Shift+Page up      |Increase placement offset by 0.1 units.                    |
|Shift+Page down    |Decrease placement offset by 0.1 units.                    |
|Home               |Reset placement offset to 0                                |


## Select tool

| Shortcut          | Description                                               |
|------------------:|-----------------------------------------------------------|
|Space              |Clear selection                                            |
|B                  |Toggle between "paint" and "rectangle" modes               |
|Delete             |Delete selected objects                                    |
|Arrow keys         |Nudge selected objects                                     |
|Page up            |Nudge selected objects up by 0.5 units                     |
|Page down          |Nudge selected objects down by 0.5 units                   |
|Shift+Page up/dn   |Clone & nudge selected objects                             |
|Shift+Arrow keys   |Clone & nudge selected objects                             |


## Dungeon painting tools

| Shortcut          | Description                                               |
|------------------:|-----------------------------------------------------------|
|Alt+Click          |Flood-fill                                                 |
|X                  |Toggle wall/floor painting mode                            |


## Grid layer tool

| Shortcut          | Description                                               |
|------------------:|-----------------------------------------------------------|
|LMB                |Paint to layer                                             |
|Ctrl+LMB           |Erase layer                                                |
|Alt+LMB            |Flood-fill                                                 |
|P                  |Rooms layer: Pick room number                              |


## Place_objects tools

| Shortcut          | Description                                               |
|------------------:|-----------------------------------------------------------|
|LMB                |Paint to layer                                             |
|Ctrl+LMB           |Erase objects from layer                                   |
|Alt+LMB            |Flood-fill layer                                           |
|Ctrl+Alt+LMB       |Flood-erase layer                                          |
|P                  |Pick object at mouse cursor as current brush value.        |
|                   |Press again to cycle through options.                      |


## Heightmap tool

| Shortcut          | Description                                               |
|------------------:|-----------------------------------------------------------|
|Shift              |Hold down to smooth                                        |
|Control            |Change brush radius using mouse wheel                      |
|Alt                |Adjust brush value or smoothing intensity using mouse wheel|
|Control+Alt        |Rotate brush using mouse wheel                             |
|P                  |Pick heightmap or texture value at mouse cursor as         |
|                   |current brush value                                        |
|B                  |Switch between texture / height channels                   |
|Ctrl+Z             |A poor man's undo                                          |
