## `__input_config()`

*Returns:* N/A (`undefined`)

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

This script holds a number of macros that customise the behaviour of Input. `__input_config()` never needs to be directly called in code, but the script and the macros it contains must be present in a project for Input to work.

**You should edit this script to customise Input for your own purposes.**

```GML
#macro INPUT_MAX_PLAYERS  4

#macro INPUT_DEFAULT_MIN_THRESHOLD  0.3
#macro INPUT_DEFAULT_MAX_THRESHOLD  1.0

#macro INPUT_BINDINGS_PER_GAMEPAD_TYPE  false

#macro INPUT_BUFFERED_REALTIME  false  //Set to <true> to use milliseconds instead
                                       //of frames for input_check_*() functions

//Source constants
#macro INPUT_DISCONNECTED        0
#macro INPUT_KEYBOARD            1
#macro INPUT_MOUSE               2
#macro INPUT_KEYBOARD_AND_MOUSE  3
#macro INPUT_GAMEPAD             4
```

&nbsp;

&nbsp;

## `input_update()`

*Returns:* N/A (`undefined`)

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

Must be called once every frame in the [Begin Step](https://manual.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FObject_Events.htm) event.

&nbsp;

&nbsp;

## `input_async_system_event()`

*Returns:* N/A (`undefined`)

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

Must be called once every frame in the [Async System](https://docs.yoyogames.com/source/dadiospice/001_advanced%20use/more%20about%20async%20events/system%20event.html) event.