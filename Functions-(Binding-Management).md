### `input_binding_get(verb, [playerIndex], [variant], [source])`

*Returns:* [Binding struct](Binding-Struct)

|Name           |Datatype       |Purpose                                                         |
|---------------|---------------|----------------------------------------------------------------|
|`verb`         |string/numeric |Verb to target                                                  |
|`[playerIndex]`|integer        |Player to target. If not specified, player 0 is used            |
|`[verb]`       |string/numeric |Variant to target. If not specified, variant `"default"` is used|
|`[source]      |[`INPUT_SOURCE`](Sources)|[Input source](Sources) to target. If not specified, the player's current source will be used|

&nbsp;

&nbsp;


### `input_bindings_write(pretty, [playerIndex])`

*Returns:* JSON as a string

|Name           |Datatype|Purpose                                                                                              |
|---------------|--------|-----------------------------------------------------------------------------------------------------|
|`pretty`       |boolean |Set to `true` to format the returned string for human readability. Set to `false` for faster encoding|
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used                                                 |

&nbsp;

&nbsp;


### `input_bindings_read(string, [playerIndex])`

### `input_bindings_copy(sourcePlayerIndex, destinationPlayerIndex)`

### `input_bindings_reset([playerIndex], [source])`