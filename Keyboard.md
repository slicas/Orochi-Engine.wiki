## **Module Documentation: orochi.keyboard**


This module provides functions to interact with keyboard input in a Python program. The functions in this module allow you to check the state of keys, detect key presses, releases, and more.

#### Keys and codes:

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

### **Functions**

#### **`is_any_key_down()`**

Check if any key is currently being held down.

- **Returns:** `True` if at least one key is being held down, otherwise `False`.

#### **`get_downed_key()`**

Get the key that is currently being held down.

- **Returns:** The key that is being held down, or `False` if no key is pressed.

#### **`key_down(key)`**

Check if a specific key is currently being held down.

- **Parameters:**
  
  - `key` (str): The name of the key to check (e.g., "0", "A", "Enter").
- **Returns:** `True` if the specified key is being held down, otherwise `False`.
  

#### **`key_pressed(key)`**

Check if a specific key was pressed in the current frame.

- **Parameters:**
  
  - `key` (str): The name of the key to check (e.g., "Space", "Shift", "1").
- **Returns:** `True` if the specified key was pressed in the current frame, otherwise `False`.
  

#### **`key_released(key)`**

Check if a specific key was released in the current frame.

- **Parameters:**
  
  - `key` (str): The name of the key to check (e.g., "Escape", "Enter", "2").
- **Returns:** `True` if the specified key was released in the current frame, otherwise `False`.
  

#### **`key_up(key)`**

Check if a specific key is currently not being held down.

- **Parameters:**
  
  - `key` (str): The name of the key to check (e.g., "a", "3", "Backspace").
- **Returns:** `True` if the specified key is not being held down, otherwise `False`.
  

### **Example Usage: `is_any_key_down()`**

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
    game.looping()   game.looping()
```

![](https://i.ibb.co/bmwcnxT/oclors.gif)

### **Example Usage: `get_downed_key()`**

```python
from orochi.game import Game

# Create a game instance
game = Game(500, 500, resizable=True)
game.init()

# Import necessary modules
from orochi.math import lerp_color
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
        draw_text(font, f"Key Pressed: {downed_key}", game.screen_width / 2, game.screen_height / 2,
                  fontsize=32, origin=(0.5, 0.5))
        pressed += downed_key
    else:
        # If no keys are held down, use a different clear color
        game.clear_color = lerp_color(game.clear_color, (184, 227, 190, 255), 0.1)
        draw_text(font, pressed, game.screen_width / 2, game.screen_height / 3, fontsize=16, origin=(0.5, 0.5),
                  color=(155, 0, 0, 255))

# Set the game update function
game.set_update(game_update)

# Main game loop
while game.running:
    # Update the game
    game.looping().running:
    game.looping()
```

![](https://i.ibb.co/vh4vYJ9/get-downed.gif)

### Keys list and usage:

```json
    "0",
    "1",
    "2",
    "3",
    "4",
    "5",
    "6",
    "7",
    "8",
    "9",
    "backspace",
    "tab",
    "enter",
    "shift",
    "ctrl",
    "alt",
    "pausebreak",
    "capslock",
    "esc",
    "space",
    "pageup",
    "pagedown",
    "end",
    "home",
    "left",
    "up",
    "right",
    "down",
    "print_screen",
    "insert",
    "delete",
    "a",
    "b",
    "c",
    "d",
    "e",
    "f",
    "g",
    "h",
    "i",
    "j",
    "k",
    "l",
    "m",
    "n",
    "o",
    "p",
    "q",
    "r",
    "s",
    "t",
    "u",
    "v",
    "w",
    "x",
    "y",
    "z",
    "leftwindowkey",
    "rightwindowkey",
    "selectkey",
    "numpad0",
    "numpad1",
    "numpad2",
    "numpad3",
    "numpad4",
    "numpad5",
    "numpad6",
    "numpad7",
    "numpad8",
    "numpad9",
    "multiply",
    "add",
    "subtract",
    "decimalpoint",
    "divide",
    "f1",
    "f2",
    "f3",
    "f4",
    "f5",
    "f6",
    "f7",
    "f8",
    "f9",
    "f10",
    "f11",
    "f12",
    "numlock",
    "scrolllock",
    "semicolon",
    "equalsign",
    "comma",
    "dash",
    "period",
    "forwardslash",
    "graveaccent",
    "openbracket",
    "backslash",
    "closebracket",
    "singlequote"
```

```python
# Example usage for key_down
if key_down("a"):
    print("The 'a' key is currently being held down.")

# Example usage for key_pressed
if key_pressed("space"):
    print("The 'Space' key was pressed in the current frame.")

# Example usage for key_released
if key_released("enter"):
    print("The 'Enter' key was released in the current frame.")

# Example usage for key_up
if key_up("1"):
    print("The '1' key is currently not being held down.")
```