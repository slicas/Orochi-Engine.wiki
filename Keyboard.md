
# Orochi Documentation - Keyboard

If your game requires access to user keyboard events, this module is perfect for you!
##   How to import this module:
```python
from orochi.keyboard import *
```
## This module contains the following components:

```python
function is_any_key_down
function get_downed_key
function key_down
function key_pressed
function key_released
function key_up
```


## is_any_key_down

### About:
The function `is_any_key_down` takes no arguments and returns a Boolean value, `True` if any key is pressed, and `False` if no keys are pressed.
    

### Usage Exemple:
#### Change the background color when a key is pressed down:
```python
from orochi.game import Game

# Create a game instance
game = Game(500, 500, resizable=True)
game.init()

# Import necessary modules
from orochi.utils import lerp_color
from orochi.keyboard import is_any_key_down

# Game update function
def game_update():
    # Check if any key is currently being held down
    if is_any_key_down():
        # If a key is held down, change the clear color
        game.clear_color = lerp_color(game.clear_color, (224, 222, 218, 255), 0.1)
    else:
        # If no keys are held down, use a different clear color
        game.clear_color = lerp_color(game.clear_color, (184, 227, 190, 255), 0.1)

# Set the game update function
game.set_update(game_update)

# Main game loop


while game.running:
    # Update the game
    game.looping()
```
![](https://camo.githubusercontent.com/25dc681e437ab6f2b482310b514586e8b741a982b1fd99e23134bfeae33c9edf/68747470733a2f2f692e6962622e636f2f626d77636e78542f6f636c6f72732e676966)
## get_downed_key

### About:
This function will return the name of the key that was triggered by the user as a string.
    

### Usage Exemple:
#### Draw the downed keys:
```python
from orochi.game import Game

# Create a game instance
game = Game(500, 500, resizable=True)
game.init()

# Import necessary modules
from orochi.utils import lerp_color
from orochi.keyboard import get_downed_key
from orochi.graphics import *

# Load a font
font = load_font("src/gamefont.ttf")
pressed = ""

# Game update function
def game_update():
    global pressed
    downed_key = get_downed_key()
    
    if downed_key:
        # If a key is held down, change the clear color
        game.clear_color = lerp_color(game.clear_color, (224, 222, 218, 255), 0.1)
        draw_text(font, f"Key Pressed: {downed_key}", game.window_width / 2, game.window_height / 2,
                  fontsize=32, origin=(0.5, 0.5))
        pressed += downed_key

    # If no keys are held down, use a different clear color
    game.clear_color = lerp_color(game.clear_color, (184, 227, 190, 255), 0.1)
    draw_text(font, pressed, game.window_width / 2, game.window_height / 3, fontsize=16, origin=(0.5, 0.5),
            color=(155, 0, 0, 255))

# Set the game update function
game.set_update(game_update)

# Main game loop
while game.running:
    # Update the game
    game.looping()

```
![](https://camo.githubusercontent.com/d1a3c7f7029a44527344f7eb57e47f5fed2f0fe336063d22900513700f42e1c7/68747470733a2f2f692e6962622e636f2f76683476594a392f6765742d646f776e65642e676966)
## key_down

### About:
  
This function will return `True` if a specific key is downed.
    

### Usage Exemple:
#### Player movement:
```python
from orochi.game import Game

# Create a game window with dimensions 500x500 that can be resized
game = Game(500, 500, resizable=True)
game.init()

# Import necessary modules
from orochi.object import *
from orochi.keyboard import get_downed_key
from orochi.graphics import *

# Create a player object at position (250, 250) with dimensions 32x32
player = Object(game, 250, 250, 32, 32)

# Define a function to draw the player object
def player_draw(player):
    draw_rect(player.x, player.y, player.width, player.height, (255, 255, 255, 255))

# Define a function to update the player object
def player_update(player):
    if key_down("d"):
        player.x += 3
    elif key_down("a"):
        player.x -= 3
    if key_down("w"):
        player.y -= 3
    elif key_down("s"):
        player.y += 3

# Set the update and draw functions for the player object
player.set_update(player_update)
player.set_draw(player_draw)

# Add the player object to the game scene
player.in_scene()

# Define a game update function
def game_update():
    pass

# Set the game update function
game.set_update(game_update)

# Main game loop
while game.running:
    game.looping()

```
![](https://i.ibb.co/wSJKMwm/move.gif)
## key_pressed

### About:
  
This function will return `True` if a specific key is being pressed.
    

### Usage Exemple:
```python
if(key_pressed("g")):
    #do something
```
## key_pressed

### About:
  
This function will return `True` if a specific key is being released.
    

### Usage Exemple:
```python
if(key_released("g")):
    #do something after key released
```
## key_pressed

### About:
  
This function returns `True` if a specific key is raised.
    

### Usage Exemple:
```python
if(key_up("g")):
    #do something if "g" is raised
```


## Keys and Codes:
```json
"0": 48,

"1": 49,

"2": 50,

"3": 51,

"4": 52,

"5": 53,

"6": 54,

"7": 55,

"8": 56,

"9": 57,

"backspace": 8,

"tab": 9,

"enter": 13,

"shift": 16,

"ctrl": 17,

"alt": 18,

"pausebreak": 19,

"capslock": 20,

"esc": 27,

"space": 32,

"pageup": 33,

"pagedown": 34,

"end": 35,

"home": 36,

"left": 263,

"up": 265,

"right": 262,

"down": 264,

"print_screen":44,

"insert": 45,

"delete": 46,

"a": 65,

"b": 66,

"c": 67,

"d": 68,

"e": 69,

"f": 70,

"g": 71,

"h": 72,

"i": 73,

"j": 74,

"k": 75,

"l": 76,

"m": 77,

"n": 78,

"o": 79,

"p": 80,

"q": 81,

"r": 82,

"s": 83,

"t": 84,

"u": 85,

"v": 86,

"w": 87,

"x": 88,

"y": 89,

"z": 90,

"leftwindowkey": 91,

"rightwindowkey": 92,

"selectkey": 93,

"numpad0": 96,

"numpad1": 97,

"numpad2": 98,

"numpad3": 99,

"numpad4": 100,

"numpad5": 101,

"numpad6": 102,

"numpad7": 103,

"numpad8": 104,

"numpad9": 105,

"multiply": 106,

"add": 107,

"subtract": 109,

"decimalpoint": 110,

"divide": 111,

"f1": 112,

"f2": 113,

"f3": 114,

"f4": 115,

"f5": 116,

"f6": 117,

"f7": 118,

"f8": 119,

"f9": 120,

"f10": 121,

"f11": 122,

"f12": 123,

"numlock": 144,

"scrolllock": 145,

"semicolon": 186,

"equalsign": 187,

"comma": 188,

"dash": 189,

"period": 190,

"forwardslash": 191,

"graveaccent": 192,

"openbracket": 219,

"backslash": 220,

"closebracket": 221,

"singlequote": 222
```

