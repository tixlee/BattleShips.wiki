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

- SeaGridAdapter.cs
- Ship.cs
- ShipName.cs
- Tile.cs
- TileView.cs
- UtilityFunctions.cs

### 4. Are some files (code or resources) not being used or not needed?
### 5. Is there a need to perform any conversion of codes? What are the tools we can use to convert the codes?
### 6. What coding standards should we used for the project? 
### 7. Are there any obvious TODO, BUG or FIXME comments in the code base that we should know about? 
* There are indeed some obvious bugs can be fixed upon first glance through the code. For example, some code that has SwinGame codes in it but it has error because it cannot be used without calling "using SwinGameSDK;". The other obvious bug that can be seen is all of the classes and enumeration do not have a namespace, in this case is "using namespace BattleShips". If there is no namespace, the code will have errors. Next, VK_SPACE that should be vk_SPACE is also obvious as the letter VK should be small letter and not capital letters.
### 8. How much of the code has been documented, and once converted what needs to be done.
### 9. List of extension ideas and new features that could be added.

