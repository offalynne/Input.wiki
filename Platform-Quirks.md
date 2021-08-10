Input works to normalize behavior across supported platforms. Each platform brings it's own eccentricities, so this work is ongoing. Herein notable issues and limitations will be documented that may impact users of Input in their implementations, or impact the experience of players of games that have implemented Input. If you encounter platform-particular problems with Input, please consider [authoring a bug report](https://github.com/JujuAdams/Input/issues) or reaching us to discuss further [on Discord](https://discord.gg/8krYCqr)

## HTML5

HTML5 (the web platform, or JavaScript) can be quite problematic in Game Maker Studio. While [recent events](https://press.opera.com/2021/01/20/opera-buys-yoyo-games-gamemaker-opera-gaming/) may indicate future improvements to the platform, the quickly-evolving nature of the spec and YoYo Games' prior longstanding deprioritization of the platform lead us to recommend developers consider open source JavaScript-native libraries such as [Phaser](https://github.com/photonstorm/phaser) as good alternatives.

Nonetheless, Input does work on HTML5.

Web browsers have their own gamepad API, as such Input does not provide [controller mapping](Controller-mapping) on the platform.

In order for gamepads to present and operate, the user must first press a button with the game in focus.

## Desktop

Input is developed, and thus most tested on Desktop platforms.

### Windows

On Windows, [controller mapping](Controller-mapping) faces some limitations imposed by the implementation of SDL2's gamepad mapping. Specifically, the runtime is using an old version of the identifying string used to differentiate controllers, resulting in the feature being marginally limited on the platform.

Input fixes a bug with the runtime (marked 'wontfix' by YYG) that prevents touchpad taps from registering as mouse clicks when they are configured to do so by system software.

### MacOS 

On MacOS, when both left and right keyboard control keys (Ctrl, Alt/Options, Cmd, Shift) are pressed, they stick. Input forces both keys to act released when either does. When the Command key is held, any subsequent keyboard input is queued for release when the Command key is. Input ignores all keys when the Command key is released.

On MacOS, Game Maker's [controller mapping](Controller-mapping) implementation has a bug regarding remapping devices in the inbuilt remapping database (marked 'fixed' by YYG, though it persists). Input fixes this with a value offset for gamepad button and axis inputs.

### Ubuntu

### Steam

Steam Overlay intercepts certain key combinations that should be avoided when building a default keyboard scheme. By default these include `F12` and `Shift+Tab`

Depending on user configuration, Steam may hide native controller devices from the Game Maker Studio runtime, presenting them as normalized virtual controllers. This is a helpful feature, but gathering more information about devices (may require extension)[https://github.com/YAL-GameMaker/steamworks.gml] beyond the scope of Input.

Steam Input and especially the Steam Controller make use of Mixed Input, an affordance Input is currently not optimized for. Support for Mixed Input should be improved in the future.

While Steam Input enables wired operation of Nintendo Switch Pro controllers, it's method of doing so is calamitous for Input. This is only a persistent problem on Windows, and will be addressed in the future.

## Mobile

## Android

### iOS and tvOS

## Console

### Switch

Input supports external keyboard on the Switch platform (defaulted off).

Switch supports external mice, though the runtime's native `mouse_..` variables and functions to not work as expected. Input's [direct mouse functions](https://github.com/JujuAdams/Input/wiki/Functions-(Mouse)) should work as expected.

On Switch, controller assignment does not issue connection events. Input monitors gamepad description changes in order to handle gamepad discovery.

### PS4 and PS5

### Xbox One and Xbox Series