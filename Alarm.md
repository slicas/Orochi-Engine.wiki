## **Module Documentation: orochi.alarm**

### **Introduction**

The `alarm` module provides a convenient way to schedule and execute functions after a specified time interval. It contains the `Alarm` class, which encapsulates the functionality of setting alarms and triggering associated actions.

### **Class: Alarm**

#### **Constructor: `Alarm(seconds, function=None)`**

Initialize an `Alarm` instance with the specified time interval and optional function.

- **Parameters:**
  - `seconds` (float): The time interval in seconds before the alarm triggers.
  - `function` (callable, optional): The function to be executed when the alarm triggers.

#### **Method: `set_function(function)`**

Set the function to be executed when the alarm triggers.

- **Parameters:**
  - `function` (callable): The function to be executed.

#### **Method: `execute()`**

Execute the alarm if the specified time interval has passed.

- If the alarm is active and the time interval has elapsed, the associated function is executed.

#### **Method: `set_time(seconds)`**

Set the time interval for the alarm.

- **Parameters:**
  - `seconds` (float): The new time interval in seconds before the alarm triggers.

#### **Method: `deactivate()`**

Deactivate the alarm, preventing it from triggering.

- The alarm will not execute its associated function until it's reactivated.

#### **Method: `activate()`**

Activate the alarm if it's currently deactivated.

- Once activated, the alarm will resume triggering as scheduled.

### **Example Usage**

```python
# Import necessary modules
from orochi.game import Game
from orochi.graphics import *
from orochi.alarm import *
from orochi.math import *
import random

# Create a game instance
game = Game(500, 500)

# Initialize the game
game.init()

# List to store rectangle positions
rects = []

# Function to generate random rectangles and add them to the list
def spawn():
    rects.append(Vector2(random.randint(0, 500), random.randint(0, 500)))

# Create an alarm to call the 'spawn' function every 2 seconds
alarm_spawn = Alarm(2, spawn)

# Game update function
def game_update():
    # Execute the alarm to generate random rectangles
    alarm_spawn.execute()

    # Draw rectangles on the screen
    for rect in rects:
        draw_rect(rect.x, rect.y, 32, 32, (255, 0, 0, 255))

# Set the game update function
game.set_update(game_update)

# Main game loop
while game.running:
    # Update the game
    game.looping()
```
<img data-align="center" alt="https://i.ibb.co/QvjMk8H/add.gif" title="" src="https://i.ibb.co/QvjMk8H/add.gif">

---

This documentation provides a clear breakdown of the `Alarm` class and its methods, along with an example showcasing how to integrate the alarm into a game loop for periodic tasks.