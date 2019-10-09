![Swinburne Logo](https://user-images.githubusercontent.com/55526227/66456350-f99c9900-ea9f-11e9-84ef-0bde690a21ac.png)
# Battleship Project Documentation

### 1. Team Members

![Lee Jia Jun](https://user-images.githubusercontent.com/55526227/66456304-dc67ca80-ea9f-11e9-8718-c1bf9db0fa91.png)
![Jason Goh](https://user-images.githubusercontent.com/55526227/66456299-d671e980-ea9f-11e9-8c80-bf75c8de1447.png)
![Robin Vashisht](https://user-images.githubusercontent.com/55526227/66456294-d4a82600-ea9f-11e9-9777-1fca9947932a.png)

1. Lee Jia Jun --------- 2. Jason Goh --------- 3. Robin Vashisht

### 2. List of functional issues. What works the way it should and what does not? 
* The code cannot be run because there are some classes and enumerations that were missing from the file. In this case, the team will have create our own classes and enumerations such as Ship.cs, ShipGame.cs, Tile.cs, TileView.cs and so on. Without these classes and enumerations, many method cannot be used.
### 3. List of all the files, description of files and where to stored them?

These are the CS files that are stored in BattleShips folder which will not be placed into any sub-folder.
- SeaGridAdapter.cs
- Ship.cs
- ShipName.cs
- Tile.cs
- TileView.cs
- UtilityFunctions.cs

These are the CS files will be stored in src folder.
- DeploymentController.cs
- DiscoveryController.cs
- EndingGameController.cs
- GameController.cs
- GameLogic.cs
- GameResources.cs
- GameState.cs
- HighScoreController.cs
- MenuController.cs

These are the CS files that will also be stored in the src folder but in another Model subfolder.
- AIHardPlayer.cs
- AIMediumPlayer.cs
- AIOption.cs
- AIPlayer.cs
- AttackResult.cs
- BattleShipsGame.cs
- Direction.cs
- ISeaGrid.cs
- Player.cs
- ResultOfAttack.cs
- SeaGrid.cs

### 4. Are some files (code or resources) not being used or not needed?
- From the bug fixing that the team had performed, all codes and resources are very important for the BattleShips Game to run. In fact, more files will need to be added and all of the codes were full utilised.
### 5. Is there a need to perform any conversion of codes? What are the tools we can use to convert the codes?
The team does not have to perform any conversion of codes since the codes are in C# that the team had learnt before, therefore the team members can understand the meaning of the codes and conversion of codes is not necessary. There are many tools that can be used to convert the codes. One of it is .NET Code Conversion, it can convert few languages such as Ruby, Python, Boo, C# and VB.NET.
### 6. What coding standards should we used for the project? 
The team is using C# programming that can be learn from internet, Object-Oriented Programming course. The team will need to know basic knowledge about C# programming such as what are classes, enumeration, how to create List, Methods, Properties, Looping and many more. The research can be done to learn more and at the same time fixing the bugs of the BattleShips Game.
### 7. Are there any obvious TODO, BUG or FIXME comments in the code base that we should know about? 
There are indeed some obvious bugs can be fixed upon first glance through the code. For example, some code that has SwinGame codes in it but it has error because it cannot be used without calling "using SwinGameSDK;". The other obvious bug that can be seen is all of the classes and enumeration do not have a namespace, in this case is "using namespace BattleShips". If there is no namespace, the code will have errors. Next, VK_SPACE that should be vk_SPACE is also obvious as the letter VK should be small letter and not capital letters.
### 8. How much of the code has been documented, and once converted what needs to be done.
The programme should build and run showing the BattleShips main menu. The user should be able to play the BattleShips game after running the compiler. The game should be able to interact with the user can there is an AI player in the game to compete with the user. It acts like an offline game.
### 9. List of extension ideas and new features that could be added.
The new features that could be added to this BattleShips game is that database could be created so the highscores in the leaderboard can be recorded and stored. The game can also be upgraded into Online mode so that the user can compete with real time online players. In this way it is more fun as the skills will be versatile and not as plain as the AIplayer in the game. In game chat also allows players to communicate and make friends from all around the world.

