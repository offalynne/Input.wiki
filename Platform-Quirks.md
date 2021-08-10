## Desktop

### Windows

### MacOS 

### Ubuntu

&nbsp;

## Console

### Switch

- Switch keyboard input is fully functional but unlikely to be needed. Switch keyboard input is therefore turned off by default. You can turn keyboard input on by [setting `INPUT_SWITCH_KEYBOARD_ALLOWED` to `true`](https://github.com/JujuAdams/Input/wiki/Functions-(System)#__input_config).

- Switch touchscreen input is fully functional. You may not want to allow this for your game, in which case you should **not** define default mouse button input on Switch (via a check against `os_type`) if you want to prevent touchscreen input from being registered by Input.

### PS4 and PS5

### Xbox One and Xbox Series X/S

&nbsp;

## Mobile Native

*The following is valid for native builds only. If you are using HTML5 for your game, please see the HTML5 section for information on platform-specific quirks.*

### iOS and tvOS

- Keyboard input is non-functional on these platforms owing to [unavoidable up-stream bugs](https://github.com/JujuAdams/Input/issues/138)

- Many gamepads are not fully supported by iOS due to limited support offered by Apple. At the time of writing, XBox One and PlayStation 4 wireless gamepads are supported by iOS, as are MFi controllers. For an up-to-date list, please check [Apple's communications](https://support.apple.com/en-us/HT210414).

### Android

- Due to up-stream bugs in the Android kernel, many gamepads do not have a functional dpad.

- Switch Joycons are not properly handled by the Android kernel. As a result, Switch Joycons cannot be supported by Input.

- Android keyboard input is sketchy and is off by default. The most significant issue is that keys regularly stick when modified using the shift key. Android keyboard input is therefore turned off by default. You can turn keyboard input on by [setting `INPUT_ANDROID_KEYBOARD_ALLOWED` to `true`](https://github.com/JujuAdams/Input/wiki/Functions-(System)#__input_config).

&nbsp;

## HTML5