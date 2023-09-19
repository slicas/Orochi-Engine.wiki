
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
    "null": 0,
    "apostrophe": 39,
    "comma": 44,
    "minus": 45,
    "period": 46,
    "slash": 47,
    "zero": 48,
    "one": 49,
    "two": 50,
    "three": 51,
    "four": 52,
    "five": 53,
    "six": 54,
    "seven": 55,
    "eight": 56,
    "nine": 57,
    "semicolon": 59,
    "equal": 61,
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
    "left_bracket": 91,
    "backslash": 92,
    "right_bracket": 93,
    "grave": 96,
    "space": 32,
    "escape": 256,
    "enter": 257,
    "tab": 258,
    "backspace": 259,
    "insert": 260,
    "delete": 261,
    "right": 262,
    "left": 263,
    "down": 264,
    "up": 265,
    "page_up": 266,
    "page_down": 267,
    "home": 268,
    "end": 269,
    "caps_lock": 280,
    "scroll_lock": 281,
    "num_lock": 282,
    "print_screen": 283,
    "pause": 284,
    "f1": 290,
    "f2": 291,
    "f3": 292,
    "f4": 293,
    "f5": 294,
    "f6": 295,
    "f7": 296,
    "f8": 297,
    "f9": 298,
    "f10": 299,
    "f11": 300,
    "f12": 301,
    "left_shift": 340,
    "left_control": 341,
    "left_alt": 342,
    "left_super": 343,
    "right_shift": 344,
    "right_control": 345,
    "right_alt": 346,
    "right_super": 347,
    "kb_menu": 348,
    "kp_0": 320,
    "kp_1": 321,
    "kp_2": 322,
    "kp_3": 323,
    "kp_4": 324,
    "kp_5": 325,
    "kp_6": 326,
    "kp_7": 327,
    "kp_8": 328,
    "kp_9": 329,
    "kp_decimal": 330,
    "kp_divide": 331,
    "kp_multiply": 332,
    "kp_subtract": 333,
    "kp_add": 334,
    "kp_enter": 335,
    "kp_equal": 336,
    "back": 4,
    "menu": 82,
    "volume_up": 24,
    "volume_down": 25
```

