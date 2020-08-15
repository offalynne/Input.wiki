### `__input_config()`

*Returns:* N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

This script holds a number of macros that customise the behaviour of Input. `__input_config()` never needs to be directly called in code, but the script and the macros it contains must be present in a project for Input to work.

**You should edit this script to customise Input for your own purposes.**

|Name                         |Typical Value|Purpose                                         |
|-----------------------------|-------------|------------------------------------------------|
|`INPUT_MAX_PLAYERS`          |`4`          |Maximum number of players that the game supports|
|`INPUT_DEFAULT_MIN_THRESHOLD`|`0.3`        |Default minimum threshold for gamepad axes      |
|`INPUT_DEFAULT_MAX_THRESHOLD`|`1.0`        |Default maximum threshold for gamepad axes      |
|`INPUT_BUFFERED_REALTIME`    |`false`      |Set to `true` to use milliseconds instead of frames for [`input_check_*()`](Functions-(Checker)) functions|
|`INPUT_HOTSWAP_DELAY`        |`200`        |Number of milliseconds between source swaps when using [`input_hotswap_tick()`](Functions-(Source-Assignment)#input_hotswap_tickplayerindex). This should be longer than a single frame (>17 ms)|
|`INPUT_HOTSWAP_ON_MOUSE_MOVEMENT`|`true`|Whether to trigger a hotswap when the mouse is moved|
|`INPUT_HOTSWAP_ON_GAMEPAD_AXIS`|`true`|Whether to trigger a hotswap when a gamepad axis is moved|
|`INPUT_SDL2_DATABASE_FILENAME`|`"sdl2.txt"`|Name of the SDL2 database to read gamepad remapping definitions from. Use an empty string to **not** load any definitions|
|`INPUT_SDL2_GP_SELECT_NAME`|`"back"`|SDL2 binding name for **gp_select** ([GameMaker's documentation](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/controls/gamepad%20input/gamepad_test_mapping.html) says "guide" but most SDL2 definitions use "back")|

&nbsp;

&nbsp;

### `input_tick()`

*Returns:* N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Must be called **once every frame** in the [Begin Step](https://manual.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FObject_Events.htm) event (typically in a persistent instance).

**N.B. This function should never be called more than once a frame.*

&nbsp;

&nbsp;

### `input_async_system_event()`

*Returns:* Boolean, if any player devices have been newly disconnected this frame

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Must be called **every frame** in the [Async System](https://docs.yoyogames.com/source/dadiospice/001_advanced%20use/more%20about%20async%20events/system%20event.html) event (typically in a persistent instance).