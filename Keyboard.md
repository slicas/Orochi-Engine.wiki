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