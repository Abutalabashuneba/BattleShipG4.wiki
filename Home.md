# Welcome to the BattleShipG4 wiki!

## Team and Title Details
Game Name: BattleShip <br/>
Team member: Chan Jun Kai, Kho Ngiap Tong, Lester Tang Jia Rui

## Overview of the Gameplay
Player assign their ships on a board and face against an oppenent. Player could not the opposing ship on the board and has to guess the position of the ship. The winning goal is to defeat all the opposing ships on the board and vice versa. 

## Game Screen and Flow
![GameFlow](https://user-images.githubusercontent.com/37761164/55457968-27e77a80-561e-11e9-93e0-2d98a0636853.PNG)
1. Program started and display the main menu page to the user
2. Player can choose to Play,Setup,Score or Quit
3. Before the game start, player has to deploy 4 ships to the 10x10 board
4. Next, the game would display a empty 10x10 board
5. Player has to guess and fire shot towards the enemey ships within the board
6. Player win by destroying all enemey ships or lose when all his/her ships are destroyed

## User Interface
1. Main menu screen
![MainMenu](https://user-images.githubusercontent.com/37761164/55458248-089d1d00-561f-11e9-8310-0fd577ee2145.jpg)
2. Deploy screen
![DeployScreen](https://user-images.githubusercontent.com/37761164/55458249-0935b380-561f-11e9-860e-81f70a14f7be.jpg)
3. Score screen
![ScoreScreen](https://user-images.githubusercontent.com/37761164/55458250-0935b380-561f-11e9-8783-923036fdd948.jpg)
4. Setup screen
![SetupScreen](https://user-images.githubusercontent.com/37761164/55458252-0935b380-561f-11e9-9b93-409e5c93d693.jpg)
5. Explosion when hit <br/>
![Explosioin](https://user-images.githubusercontent.com/37761164/55458273-1c488380-561f-11e9-8047-f72303854716.png)

## Gameplay
* Player takes turn to fire
* Shots hit grants the player 1 more chance to fire
* Destroy enemy ship by hitting the whole part of the ship on the board
* Win by destroying all enemy's ships

## Assets
1. The game consists of 33 images including
* Ship images
* Explosion images
* Main page image
* Deploy, start game, randomize buttons images
* Loader images (empty/full)
* File Dialog, Folder images

2. A total of 4 fonts
* arial
* cour
* ffacess
* maven_pro_regular

3. Sounds to provide feedback
* error sound
* hit sound
* watershot sound
* winner sound
* lose sound
* sink sound
* Game start sound
* Horrordrone sound

4. A text file to store users' score

## Bugs
- The selected position is different from what actually clicked.
- There is problem in rotating the ships.
- Refresh will reset all the ship to the default places which not only the ship i selected to be reset.