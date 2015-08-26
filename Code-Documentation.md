#**Existing Code Documentation**

**DeploymentController.vb**    
* This file is well documented.
* This file controls the players actions during the deployment phase.

**DiscoveryController.vb**
* This file is well documented.
* The battle phase is handled by the DiscoveryController.

**EndingGameController.vb**    
* This file is well documented.
* The EndingGameController is responsible for managing the interactions at the end of a game.

**GameController.vb**    
* This file is well documented.
* The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

**GameLogic.vb**    
* This file is well documented.
* This file acts as the main for the project. It's job is to load resources, draw the screen and handle user input.

**GameResources.vb**    
* Certain parts of the file are documented, undocumented portions are fairly self explanatory.
* This file is responsible for loading fonts, images, sounds, music.

**GameState.vb**    
* This file is well documented.
* The Gamestates represent the state of the Battleships game play. This is used to ontrol the actions and view displayed to the player.

**HighScoreController.vb**    
* This file is well documented.
* Controls displaying and collecting high score data.

**MenuController.vb**    
* This file is well documented.
* The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

**UtilityFunctions.vb**    
* This file lacks documentation for some public and private functions.
* This file includes a number of utility methods for drawing and interaction with the mouse.

## **Model**

### AI

**AIHardPlayer.vb**
* This file has comprehensive documentation for all functions.
* AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship titles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.

**AIMediumPlayer.vb**
* This file has comprehensive documentation for all functions.
* The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship.

**AIOption.vb**
* This file has documentation for the enum it contains.
* The file contains an enum for the different AI levels.

**AIPlayer.vb**
* This file has comprehensive documentation for all functions.
* The AIPlayer is a type of player. It can only deploy ships, it also has the functionality to generate coordinates and shoot at tiles.







