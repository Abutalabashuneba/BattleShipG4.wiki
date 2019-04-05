## Coding Standard 
* use PascalCasing for class names and method names
-
* use camelCasing for method arguments and local variables
-
* use predefined type names instead of system type name like Int 16, Single, UInt64, etc
-
* use noun or noun phrases to name a class
-
* vertically align curly brackets
-
* declare all member variables at the top of a class, with static variables at very top
-

## Functional issues

## List of all files
BattleShipG4
* bin (includes necessary files after building and store the exe file)
* lib (dll files are mostly stored here)
* Resources (contains all the resources required including fonts,animations,bundles,images,panels and sound)
* src (contains all the source code)
* build (script to build the program)
* clean (clean the build/temp files)
* contributors (has information onto the contributors)
* README (contains message for the user)
*run (script to run the program after building it)

BattleShipG4\src
* A model folder including more source code
* DeploymentController (controls the player action during deployment phase)
* DiscoveryController (handle the actions of player during game phase)
* EndingGameController (output the end game screen)
* GameController (manage user input and display the current state of the game)
* GameLogic (main program)
* GameResources (stores all the resources file)
* GameState (an enum file consisting of 8 type)
* HighScoreController (control and display high score)
* MenuController (handles the ui interaction for main menu,setting menu)
* UtilityFunctions (contains method for drawing and interaction with the mouse)

BattleShipG4\src\Model
* AIHardPlayer (contains implementation of hard AI)
* AIMediumPlayer (contains implementation of medium AI)
* AIOption (enum of AIOption)
* AIPlayer (contains implementaion of AI)
* AttackResult (output result after every shots)
* BattleShipsGame (control the game flow)
* Direction (enum of Direction)
* ISeaGrid (an interface that hold signature to display and allow player to shoot on the grid)
* Player (contains implementation of player)
* ResultOfAttack (enum of ResultOfAttack)
* SeaGrid (is the grid which the ships were deployed)
* SeaGridAdapter (mask the position of the ship) 
* Ship (contains details about the ship)
* ShipName (enum of ShipName)
* Tile (knows its coordinate and state)
* TileView (enum of TileView)

## Resource not being used

## Tools for converting

## Bugs
* The selected position is different from what actually clicked.
* There is problem in rotating the ships.
* Refresh will reset all the ship to the default places which not only the ship i selected to be reset.

## Extension of ideas