## Coding Standard 
* use PascalCasing for class names and method names <br/>
![](https://user-images.githubusercontent.com/48543827/55631907-ae04ec00-57eb-11e9-94f3-8c2973265a2a.PNG)
* use camelCasing for method arguments and local variables <br/>
![](https://user-images.githubusercontent.com/48543827/55631908-ae9d8280-57eb-11e9-8cf7-cf6f89722a55.PNG)
* use predefined type names instead of system type name like Int 16, Single, UInt64, etc <br/>
![](https://user-images.githubusercontent.com/48543827/55631909-ae9d8280-57eb-11e9-960d-7d8126385ed2.PNG)
* use noun or noun phrases to name a class <br/>
![](https://user-images.githubusercontent.com/48543827/55631911-ae9d8280-57eb-11e9-871b-dddd2f9ded9c.PNG)
* vertically align curly brackets <br/>
![](https://user-images.githubusercontent.com/48543827/55631912-af361900-57eb-11e9-8e26-e4a89bf8bdf9.PNG)
* declare all member variables at the top of a class, with static variables at very top <br/>
![](https://user-images.githubusercontent.com/48543827/55631913-af361900-57eb-11e9-9f57-5adcbb4e7637.PNG)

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

## Tools for converting
ICSharp Code Converter <br/>
https://codeconverter.icsharpcode.net/

## Bugs/Functional issues
* The selected position is 3 row different from what actually clicked.
* Grid is inaccurate from what is selected or click while deploy ship
* There is problem in rotating the ships.
* Refresh will reset all the ship to the default places which not only the ship i selected to be reset.
* Arrow button up is not clickable.
* The ship will be gone when the selected grid is stacked
* The button up and right is not consistent while input from keyboard (left key will assign right button and down key will assign up button)
* The shots is counted while the grid selected is already attacked.
* After win, the character cant show full 3 char in the text box.
* The High score will not be record after rerun the game.
* The winner word will not show up when the player win the game (sometimes).

## Extension of ideas

## TODO
* AIHardPlayer - line 175
* Player - line 122 and line 200
* Tile - line 24

## Things to do after code conversion
* Fix the error existed
1. Adding class name before certain methods
2. Fix the switch case (removing object keyword)
3. Add in any missing documentation
4. Fix method such as missing x and y (SeaGrid)
5. Download the required files from swingame
6. Validate functionalities remain the same
7. Fix code which is unreachable
8. Repositioned some xml documentation 