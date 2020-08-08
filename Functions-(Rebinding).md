### `input_rebind_start(verb, [playerIndex], [variant])`

*Returns:* N/A (`undefined`)

|Name           |Datatype       |Purpose                                                         |
|---------------|---------------|----------------------------------------------------------------|
|`verb`         |string/numeric |Verb to target                                                  |
|`[playerIndex]`|integer        |Player to target. If not specified, player 0 is used            |
|`[variant]`    |string/numeric |Variant to target. If not specified, variant `"default"` is used|

&nbsp;

&nbsp;

### `input_rebind_result()`

*Returns:* New [binding struct](Binding-Struct), or `undefined` if the **Rebinding** feature is not active

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

&nbsp;

&nbsp;

### `input_rebind_end()`

*Returns:* N/A (`undefined`)

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |