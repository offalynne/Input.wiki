### `__input_config()`

*Returns:* N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

This script holds a number of macros that customise the behaviour of Input. `__input_config()` never needs to be directly called in code, but the script and the macros it contains must be present in a project for Input to work.

**You should edit this script to customise Input for your own purposes.**

|Name                             |Typical Value|Purpose                                                                                                                                              |
|---------------------------------|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
|`INPUT_MAX_PLAYERS`              |`4`          |Maximum number of players that the game supports                                                                                                     |
|`INPUT_MAX_ALTERNATE_BINDINGS`   |`2`          |Maximum number of alternate bindings per verb per input source                                                                                       |
|`INPUT_DEFAULT_MIN_THRESHOLD`    |`0.3`        |Default minimum threshold for gamepad axes. This value is used for detecting gamepad input in [`input_hotswap_tick()`](https://github.com/JujuAdams/Input/wiki/Functions-(Source-Assignment)#input_hotswap_tickplayerindex) so make sure you set it above `0.0`|
|`INPUT_DEFAULT_MAX_THRESHOLD`    |`1.0`        |Default maximum threshold for gamepad axes                                                                                                           |
|                                 |             |                                                                                                                                                     |
|`INPUT_TIMER_MILLISECONDS`       |`false`      |Set to `true` to use milliseconds instead of frames for [`input_check_*()`](Functions-(Checker)) functions                                           |
|`INPUT_DOUBLE_DELAY`             |`12`         |Delay between key presses for it to register as a double press. Whether this is in frames or milliseconds is controlled by `INPUT_TIMER_MILLISECONDS`|
|`INPUT_HISTORY_LENGTH`           |`20`         |Maximum number of verb events to record. Each event is a struct containing the time, verb name, and verb value                                       |
|                                 |             |                                                                                                                                                     |
|`INPUT_HOTSWAP_DELAY`            |`200`        |Number of milliseconds between source swaps when using [`input_hotswap_tick()`](Functions-(Source-Assignment)#input_hotswap_tickplayerindex). This should be longer than a single frame (>17 ms at 60FPS)|
|`INPUT_HOTSWAP_ON_GAMEPAD_AXIS`  |`true`       |Whether to trigger a hotswap when a gamepad axis is moved                                                                                            |
|`INPUT_HOTSWAP_ON_MOUSE_MOVEMENT`|`true`       |Whether to trigger a hotswap when the mouse is moved                                                                                                 |
|`INPUT_MOUSE_MODE`               |`0`          |What coordinate system to use for the mouse position. `0` = view-space, `1` = GUI-space, `2` = device-space                                          |
|`INPUT_MOUSE_MOVE_DEADZONE`      |`2`          |Size of the deadzone for detecting mouse movement, measured in pixels                                                                                |
|                                 |             |                                                                                                                                                     |
|`INPUT_SDL2_REMAPPING`           |`true`       |Name of the SDL database to read gamepad remapping definitions from. Use an empty string to **not** load any definitions                             |
|`INPUT_SDL2_ALLOW_EXTERNAL`      |`true`       |Whether to allow external SDL2 database loading from environment variable `%SDL_GAMECONTROLLERCONFIG%`                                               |
|`INPUT_SDL2_ALLOW_GUIDE`         |`false`      |Whether to allow use of SDL2's "guide" binding, accessed using the gp_guide macro. This generally only works with DInput controllers                 |
|`INPUT_SDL2_ALLOW_MISC1`         |`false`      |Whether to allow use of SDL2's "misc1" binding, accessed using the gp_misc1 macro. What this maps to varies from controller to controller            |
|                                 |             |                                                                                                                                                     |
|`INPUT_SIMPLIFY_CONTROLLER_TYPES`|`true`       |Whether to alias the controller database to easier-to-use types                                                                                      |

&nbsp;

&nbsp;

### `input_tick()`

*Returns:* N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Must be called **once every frame** in the [Begin Step](https://manual.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FObject_Events.htm) event (typically in a persistent instance).

*N.B. This function should never be called more than once a frame.*