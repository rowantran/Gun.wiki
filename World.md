Most of the game is controlled by the World. When on the GameScreen, each tick calls the World.update function and the World.deleteMarkedForDeletion function.

The World.update function behaves differently based on several variables. The activity variable is based on whether the game is displaying the pause screen. The roomChange variable is based on whether the game is transitioning between rooms.

## If the rooms are currently changing:
- The roomChange variable will be between 1 and 4
