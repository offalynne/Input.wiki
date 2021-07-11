List of possible return strings for [Input binding names](Functions-(Bindings)#input_binding_get_namebinding)

## Mouse

| Mouse button          |                       |                       |
|-----------------------|-----------------------|-----------------------|
| `mouse button left`   | `mouse button right`  | `mouse button middle` |
| `mouse button back`   | `mouse button forward`| `mouse button unknown`|

| Mouse wheel           |                       |
|-----------------------|-----------------------|
| `mouse wheel up`      | `mouse wheel down`    |

## Gamepad

|Gamepad button                       |                                     |                                  |                                   |
|-------------------------------------|-------------------------------------|----------------------------------|-----------------------------------|
| `gamepad button a`                  | `gamepad button b`                  | `gamepad button x`               | `gamepad button y`                |
| `gamepad button shoulder l`         | `gamepad button shoulder r`         | `gamepad button trigger l`       | `gamepad button trigger r`        |
| `gamepad button select`             | `gamepad button start`              | `gamepad button guide`           | `gamepad button misc 1`           |
| `gamepad button dpad up`            | `gamepad button dpad down`          | `gamepad button dpad left`       | `gamepad button dpad right`       |
| `gamepad button thumbstick l left`  | `gamepad button thumbstick l right` | `gamepad button thumbstick l up` | `gamepad button thumbstick l down`|
| `gamepad button thumbstick r left`  | `gamepad button thumbstick r right` | `gamepad button thumbstick r up` | `gamepad button thumbstick r down`|
| `gamepad button thumbstick l click` | `gamepad button thumbstick r click` | `gamepad button unknown`         |

| Gamepad axis                      |                                   |                                   |                                   |
|-----------------------------------|-----------------------------------|-----------------------------------|-----------------------------------|
| `gamepad axis trigger l`          | `gamepad axis trigger r`          |                                   |                                   |
| `gamepad axis thumbstick l left`  | `gamepad axis thumbstick l right` | `gamepad axis thumbstick l up`    | `gamepad axis thumbstick l down`  |
| `gamepad axis thumbstick r left`  | `gamepad axis thumbstick r right` | `gamepad axis thumbstick r up`    | `gamepad axis thumbstick r down`  |
| `gamepad axis unknown`            |


## Keyboard

|Keys      |          |          |
|----------|----------|----------|
| `0`-`9`  | `A`-`Z`  |`F1`-`F24`|

| Symbols | | | | | | | | | | | |                                       |
|---|---|---|---|---|---|---|---|---|-------------------|---|---|-------|
|`|`|`;`|`=`|`,`|`-`|`.`|`/`|`'`|`[`|<code>&bsol;</code>|`]`|`#`|`` ` ``|


|Numpad        |            |            |
|--------------|------------|------------|
| `numpad 0-9` | `numpad /` | `numpad .` |
| `numpad *`   | `numpad +` | `numpad -` |

| Command        |                |                |               |
|----------------|----------------|----------------|---------------|
| `arrow up`     | `arrow down`   | `arrow left`   | `arrow right` |
| `escape`       | `backspace`    | `space`        | `tab`         |
| `enter`        | `home`         | `end`          | `insert`      | 
| `delete`       | `page up`      | `page down`    | `print screen`|
| `shift`        | `right shift`  | `left shift`   | `pause break`  |
| `ctrl`         | `right ctrl`   | `left ctrl`    |               |
| `alt`          | `right alt`    | `left alt`     |               |
            
|Miscellaneous            |             |                   |
|-------------------------|-------------|-------------------|
|`clear`                  |`help`       |`menu`<sup>1</sup> |
|`capslock`               |`scroll lock`|`numlock`          |
|`left meta`<sup>2</sup>  |`right meta`<sup>2</sup> |       |
<sub><sup>1</sup> Apps<br>
<sup>2</sup> Windows, Command (Mac), Search (Chrome OS)</sub>


## Note:

*Values falling outside the above-specified range including letters with diacritics and non-latin characters fall back to the string they produce via [`keyboard_lastchar`](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Game_Input/Keyboard_Input/keyboard_lastchar.htm).*