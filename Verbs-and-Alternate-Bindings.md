Input uses a "verb interface" to coalesce input into easily managed instructions. Verbs are the basic input actions you want to expose to a player; this includes things like jumping, shooting, pausing the game, or moving in a particular direction. By using verbs we **abstract** user input so that we can change [input source](Input-Sources) whilst playing the game without needing to change anything else. Using verbs also allows for easier control rebinding.

When using Input, you'll need to define your own verb names. A verb name can be either a **string** or a **number**. It is recommend that you use an enum or some macros to store your verb names, but you're welcome to use whatever verb names that suit you.

```GML
//// Game Start event ////

//Declare an enum that stores verb names
enum eVerb
{
    Up,
    Down,
    Shoot,
}

//Bind keyboard controls to verbs
input_default_key(vk_up, eVerb.Up);
input_default_key(vk_down, eVerb.Down);
input_default_key(vk_space, eVerb.Shoot);



//// Step event ////

//Move the player if the Up or Down verb is activated
if (input_check(eVerb.Up)) y -= 4;
if (input_check(eVerb.Down)) y += 4;

//If the player pressed the "Shoot" button, shoot a bullet
if (input_check_press(eVerb.Shoot)) shoot_bullet(x, y);
```