The main part of the program begins here.

- The assets are loaded from the folder
- The SpriteBatch is created, used for drawing sprites in the Renderer
- The World is created, where much of the gameplay is run
- The Renderer is created, which renders the screen for much of the game
- The music is loaded and looped if the Settings.MUTE variable is not active

At the end of its creation function, the GunGame sets the screen to a MenuScreen, where the program continues.