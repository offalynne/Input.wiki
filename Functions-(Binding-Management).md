### `input_binding_get(verb, [playerIndex], [variant], [source])`

*Returns:* [Binding struct](Binding-Struct)

|Name           |Datatype       |Purpose                                                              |
|---------------|---------------|---------------------------------------------------------------------|
|`verb`         |string/numeric |Verb to target                                                       |
|`[playerIndex]`|integer        |Player to target. If not specified, player 0 is used                 |
|`[verb]`       |string/numeric |Verb variant to target. If not specified, variant `"default"` is used|
|`[source]      |[`INPUT_SOURCE`](Sources)|[Input source](Sources) to target. If not specified, the player's current source will be used|

&nbsp;

&nbsp;


### `input_bindings_write(pretty, [playerIndex])`

### `input_bindings_read(string, [playerIndex])`

### `input_bindings_copy(sourcePlayerIndex, destinationPlayerIndex)`

### `input_bindings_reset([playerIndex], [source])`