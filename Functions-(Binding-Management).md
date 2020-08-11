### `input_rebind_tick(verb, [playerIndex], [alternate])`

*Returns:* Integer, indicating state. See below.

|Name              |Datatype       |Purpose                                                                                   |
|------------------|---------------|------------------------------------------------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)|[Verb](Verbs-and-Alternate-Bindings) to rebind                       |
|`[playerIndex]`   |integer        |Player to target. If not specified, player 0 is used                                      |
|`[alternate]`     |integer        |[Alternate binding](Verbs-and-Alternate-Bindings) to rebind. If not specified, `0` is used|

This function handles verb rebinding for you by using an internal system. Call this function **every frame** when you want to allow a verb to be rebound. You can call this function simultaneously for more than one player, but don't call this function for multiple verbs for the same player.

Only bindings for the player's current [input source](Input-Sources) can be rebound and if the player's [input source](Input-Sources) changes whilst waiting for input this function will return `INPUT_REBIND_EVENT.ERROR`. If a player chooses a key that's already bound to another verb (or an [alternate binding](Verbs-and-Alternate-Bindings) for a verb) then the old binding and the new binding will be swapped over.

`input_rebind_tick()` will return the following values:

|Value                       |Event
|----------------------------|------------------------------------------------------------------------------|
|`INPUT_REBIND_EVENT.ERROR`  |An error has occurred                                                         |
|`INPUT_REBIND_EVENT.WAITING`|Waiting for player input                                                      |
|`INPUT_REBIND_EVENT.SUCCESS`|The player has newly rebound the given verb this frame                        |

&nbsp;

&nbsp;

### `input_rebind_undo()`

*Returns:* N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Undoes the previous rebinding operation performed by [`input_rebind_tick()`](Functions-(Binding-Management)#input_rebind_tickverb-playerindex-alternate). This is useful if you want to prevent players from rebinding certain keys.

To work properly, this function must be called in the same frame as [`input_rebind_tick()`](Functions-(Binding-Management)#input_rebind_tickverb-playerindex-alternate) and before the execution of any subsequent [`input_rebind_tick()`](Functions-(Binding-Management)#input_rebind_tickverb-playerindex-alternate).

&nbsp;

&nbsp;

### `input_binding_get(verb, [source], [playerIndex], [alternate])`

*Returns:* Struct. See below.

|Name           |Datatype       |Purpose                                                                                                            |
|---------------|---------------|-------------------------------------------------------------------------------------------------------------------|
|`verb`         |[verb](Verbs-and-Alternate-Bindings)|[Verb](Verbs-and-Alternate-Bindings) to target                                                |
|`[source]`     |[`INPUT_SOURCE`](Input-Sources)|[Input source](Input-Sources) to target. If not specified, the player's current source will be used|
|`[playerIndex]`|integer        |Player to target. If not specified, player 0 is used                                                               |
|`[alternate]`  |integer        |[Alternate binding](Verbs-and-Alternate-Bindings) to target. If not specified, `0` is used                         |

This function returns a struct that describes the binding for the given verb. It has the following member variables:

|Variable       |Datatype|Purpose                    |
|---------------|--------|---------------------------|
|`type`         |string  |Type of binding, one of the following:<br>`"key"` `"gamepad button"` `"gamepad axis"` `"mouse button"` `"mouse wheel up"` `"mouse wheel down"`|
|`value`        |integer |[Keycode](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/controls/keyboard%20input/index.html), [gamepad button](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/controls/gamepad%20input/index.html), [gamepad axis](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/controls/gamepad%20input/index.html), or [mouse button](https://docs.yoyogames.com/source/dadiospice/002_reference/mouse,%20keyboard%20and%20other%20controls/mouse%20input/index.html) that this binding uses. This variable is `undefined` for `"mouse wheel up"` and `"mouse wheel down"` types|
|`axis_negative`|boolean |Whether this binding expects negative values (`"gamepad axis"` type only)|

&nbsp;

&nbsp;

### `input_bindings_reset([source], [playerIndex])`

*Returns:* N/A (`undefined`)

|Name           |Datatype       |Purpose                                                                                                     |
|---------------|---------------|------------------------------------------------------------------------------------------------------------|
|`[source]`     |[`INPUT_SOURCE`](Input-Sources)|[Input source](Input-Sources) to target. If not specified, binding for all sources are reset|
|`[playerIndex]`|integer        |Player to target. If not specified, bindings for all players are reset                                      |

&nbsp;

&nbsp;


### `input_bindings_write(pretty, [playerIndex])`

*Returns:* JSON encoded as a string

|Name           |Datatype|Purpose                                                                                              |
|---------------|--------|-----------------------------------------------------------------------------------------------------|
|`pretty`       |boolean |Set to `true` to format the returned string for human readability. Set to `false` for faster encoding|
|`[playerIndex]`|integer |Player to target. If not specified, all player bindings are encoded                                  |

&nbsp;

&nbsp;


### `input_bindings_read(string, [playerIndex])`

*Returns:* N/A (`undefined`)

|Name           |Datatype|Purpose                                                                                              |
|---------------|--------|-----------------------------------------------------------------------------------------------------|
|`string`       |string  |JSON encoded as a string, as returned by [`input_bindings_write()`](Functions-(Binding-Management)#input_bindings_writepretty-playerindex)|
|`[playerIndex]`|integer |Player to target. If not specified, all player bindings are set                                      |

&nbsp;

&nbsp;

### `input_bindings_copy(source, destination)`

*Returns:* N/A (`undefined`)

|Name         |Datatype|Purpose                     |
|-------------|--------|----------------------------|
|`source`     |integer |Player to copy bindings from|
|`destination`|integer |Player to copy bindings to  |