# ![](https://i.ibb.co/4ddXcbv/icons8-clock-50.png) Orochi Documentation - Alarm

If your game requires functions to be precisely triggered after a certain amount of time, this module is perfect for you. The Alarm module allows you to execute functions after a predetermined time.

## This module contains the following components:

```python
class Alarm
```


## Alarm

### Parameters:

    ```python
    class Alarm(secounds : float,function : function|method ,debug : bool,debug_ID : str)
    ```

-   `seconds`: This parameter receives the time in seconds after which the function will be executed. It is a required parameter.
    
-   `function`: This parameter receives the function that the Alarm will execute after the specified time. This parameter is not mandatory, but without it, the Alarm will not execute anything.
    
-   `debug`: This parameter receives a boolean value for the debug mode. This mode is useful to get more detailed information about what is happening during the execution of the alarm. Remember to disable this mode when compiling your game; use it only when necessary. It is not obligatory!
    
-   `debug_ID`: This parameter receives a string value that serves as an identifier for the alarm during debug prints. It is not obligatory!
    

### Attributes:

-   `seconds`: You can modify the time in seconds at any moment by accessing this attribute. For example:
    ```python
    my_timer = Alarm(10) # I don't like this timer, it's too long
    my_timer.seconds = 2  # I'll decrease the time
    ```
- `active`: This attribute determines whether the `Alarm` is active or not. By default, it's active. If you want it to no longer execute any functions, regardless of whether it reached its time goal or not, change its value to `False`. Example:
	```python
	my_timer = Alarm(10)  # I want my timer to only add 10 and nothing more
	def add_value():
	    global value, my_timer
	    value += 10
	    my_timer.active = False
	my_timer.set_function(add_value)  # Now it won't be able to add more than 10

	```
- `store`: Similar to `Object.store`, with this attribute, you can store values within the object safely. Example:
	```python
	value = 0
	# Creating an alarm object with an initial limit of 10
	my_timer = Alarm(10)

	# Defining the amount of value to be added in the alarm
	my_timer.profile.amount_to_add = 10

	# Defining the function to be executed when the alarm triggers
	def add_value():
	    global value, my_timer
	    value += my_timer.profile.amount_to_add  # Adding the defined amount to the global value
	    my_timer.profile.amount_to_add += 10  # Increasing the amount to be added for the next time

	# Associating the add_value function with the alarm
	my_timer.set_function(add_value)

	# In this code, we're creating an alarm object with an initial limit of 10.
	# We define a specific amount to be added every time the alarm triggers.
	# The value to be added to the value will be the amount_to_add stored in the alarm

	```

### Methods:

-   `set_function`: This method adds a function to the Alarm and requires a mandatory "function" argument. This method is useful for changing functions or adding a function that wasn't initially defined. Here's its structure:

	```python
	set_function(function:function|method):
	```

-   `execute`: This method dependently executes the countdown operation until the Alarm function is executed. If the execute method stops being called in the loop, the countdown to the execution of the function will also stop. This method takes no arguments. Here is its structure:
    
    ```python
    execute()
    ```
    
-  `start`: This method independently executes the countdown operation until the Alarm's function is executed. The start method doesn't need to be within a loop to execute its function after the specified time. This method receives an argument for the "game" parameter, where you'll place the object of the `Game` class. Here's its structure:
    
    ```python
    start(self,game:Game)
    ```
    
-   `set_time`: This method changes the time at which the Alarm will execute its function. It's useful for changing the Alarm's time after its function has been executed. This method receives an argument for the required "seconds" parameter. Here's its structure:
	```python
	set_time(secounds : float)
	```
### Usage Examples:
#### Entity Spawner:
```python
# Importing necessary modules and classes
from orochi.game import Game

# Creating a game instance with dimensions 500x500
game = Game(500, 500)
game.init()

# Importing required components
from orochi.object import *
from orochi.graphics import *
from orochi.community import random_color
from orochi.alarm import Alarm
from orochi.tag import Tag

# Loading a font
font = load_font("src/gamefont.ttf")

# Defining a tag for objects (in this case, cats)
cats = Tag("cats")

# Loading an image for a game object
prop_image = load_texture("src/cat.png")

# Function to update the rotation angle of a cat object
def cat_update(cat):
    cat.angle += 1

# Function to spawn objects
def spawn():
    object_instantiate(game, random.randint(10, 490), random.randint(10, 490), 32, 32,
                       image=prop_image, tint=random_color(False), tags=['cats'],
                       update=cat_update, origin=.5)

# Creating an alarm to control spawning of objects
prop_spawner = Alarm(2, spawn)

# Function to update the game state
def game_update():
    prop_spawner.execute()  # Execute the object spawning alarm
    draw_text(font, f"Cats: {len(cats.get_objects())}", 10, 10)  # Display the number of cat objects

# Setting the update function for the game instance
game.set_update(game_update)

# Main game loop
while game.running:
    game.looping()  # Run the game loop





```
![Result](https://i.ibb.co/TBKdshr/cats.gif)
