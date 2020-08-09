### `input_rebind_tick(verb, callbackFunction, [playerIndex], [variant])`

*Returns:* N/A (`undefined`)

|Name              |Datatype       |Purpose                                                                                   |
|------------------|---------------|------------------------------------------------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)|[Verb](Verbs-and-Alternate-Bindings) to rebind                       |
|`callbackFunction`|function/method|Function to call when the player provides a new binding                                   |
|`[playerIndex]`   |integer        |Player to target. If not specified, player 0 is used                                      |
|`[alternate]`     |integer        |[Alternate binding](Verbs-and-Alternate-Bindings) to rebind. If not specified, `0` is used|

&nbsp;

&nbsp;

### `input_binding_get(verb, [playerIndex], [variant], [source])`

*Returns:* [Binding struct](Binding-Structs)

|Name           |Datatype       |Purpose                                                                                                            |
|---------------|---------------|-------------------------------------------------------------------------------------------------------------------|
|`verb`         |[verb](Verbs-and-Alternate-Bindings)|[Verb](Verbs-and-Alternate-Bindings) to target                                                |
|`[playerIndex]`|integer        |Player to target. If not specified, player 0 is used                                                               |
|`[alternate]`  |integer        |[Alternate binding](Verbs-and-Alternate-Bindings) to target. If not specified, `0` is used                         |
|`[source]`     |[`INPUT_SOURCE`](Input-Sources)|[Input source](Input-Sources) to target. If not specified, the player's current source will be used|

&nbsp;

&nbsp;

### `input_bindings_reset([playerIndex], [source])`

*Returns:* N/A (`undefined`)

|Name           |Datatype       |Purpose                                                         |
|---------------|---------------|----------------------------------------------------------------|
|`[playerIndex]`|integer        |Player to target. If not specified, player 0 is used            |
|`[source]`     |[`INPUT_SOURCE`](Input-Sources)|[Input source](Input-Sources) to target. If not specified, the player's current source will be used|

&nbsp;

&nbsp;


### `input_bindings_write(pretty, [playerIndex])`

*Returns:* JSON encoded as a string

|Name           |Datatype|Purpose                                                                                              |
|---------------|--------|-----------------------------------------------------------------------------------------------------|
|`pretty`       |boolean |Set to `true` to format the returned string for human readability. Set to `false` for faster encoding|
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used                                                 |

&nbsp;

&nbsp;


### `input_bindings_read(string, [playerIndex])`

*Returns:* N/A (`undefined`)

|Name           |Datatype|Purpose                                                                                              |
|---------------|--------|-----------------------------------------------------------------------------------------------------|
|`string`       |string  |JSON encoded as a string, as returned by [`input_bindings_write()`](Functions-(Binding-Management)#input_bindings_writepretty-playerindex)|
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used                                                 |

&nbsp;

&nbsp;

### `input_bindings_copy(source, destination)`

*Returns:* N/A (`undefined`)

|Name         |Datatype|Purpose                     |
|-------------|--------|----------------------------|
|`source`     |integer |Player to copy bindings from|
|`destination`|integer |Player to copy bindings to  |