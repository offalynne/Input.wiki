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


### `input_bindings_write([playerIndex])`

*Returns:* JSON encoded as a string

|Name           |Datatype|Purpose                                                            |
|---------------|--------|-------------------------------------------------------------------|
|`[playerIndex]`|integer |Player to target. If not specified, all player bindings are encoded|

&nbsp;

&nbsp;


### `input_bindings_read(string, [playerIndex])`

*Returns:* N/A (`undefined`)

|Name           |Datatype|Purpose                                                                                              |
|---------------|--------|-----------------------------------------------------------------------------------------------------|
|`string`       |string  |JSON encoded as a string, as returned by [`input_bindings_write()`](Functions-(Binding-Management)#input_bindings_writeplayerindex)|
|`[playerIndex]`|integer |Player to target. If not specified, all player bindings are set                                      |

&nbsp;

&nbsp;

### `input_bindings_copy(source, destination)`

*Returns:* N/A (`undefined`)

|Name         |Datatype|Purpose                     |
|-------------|--------|----------------------------|
|`source`     |integer |Player to copy bindings from|
|`destination`|integer |Player to copy bindings to  |