### `input_axis_threshold_set(axis, min, max, [playerIndex])`

*Returns:* N/A (`undefined`)

|Name           |Datatype|Purpose                                             |
|---------------|--------|----------------------------------------------------|
|`axis`         |real    |[Gamepad axis](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/controls/gamepad%20input/index.html) to target|
|`min`          |real    |Minimum threshold value                             |
|`max`          |real    |Maximum threshold value                             |
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used|

&nbsp;

&nbsp;

### `input_axis_threshold_get(axis, [playerIndex])`

*Returns:* Two-element array, containing the minimum and maximum thresholds

|Name           |Datatype|Purpose                                             |
|---------------|--------|----------------------------------------------------|
|`axis`         |real    |[Gamepad axis](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/controls/gamepad%20input/index.html) to target|
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used|

&nbsp;

&nbsp;

### `input_consume(verb, [playerIndex])`

*Returns:* N/A (`undefined`)

|Name           |Datatype      |Purpose                                             |
|---------------|--------------|----------------------------------------------------|
|`verb`         |string/numeric|Verb to consume                                     |
|`[playerIndex]`|integer       |Player to target. If not specified, player 0 is used|

&nbsp;

&nbsp;

### `input_hotswap([playerIndex])`

*Returns:* N/A (`undefined`)

|Name           |Datatype      |Purpose                                             |
|---------------|--------------|----------------------------------------------------|
|`[playerIndex]`|integer       |Player to target. If not specified, player 0 is used|

&nbsp;

&nbsp;

### `input_key_to_name(key)`

*Returns:* String, the human-readable name of the keyboard key

|Name |Datatype|Purpose       |
|-----|--------|--------------|
|`key`|integer |[Key](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/controls/keyboard%20input/index.html) to target|