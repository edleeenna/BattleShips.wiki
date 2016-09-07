## AIHardPlayer.cs
AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship
is not destroyed it will shoot the other way. Ship still not destroyed, then
the AI knows it has hit multiple ships. Then will try to destoy all around tiles
that have been hit.

## AIMediumPlayer.cs
The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship
if it has found a ship

## SeaGridAdapter.cs
The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is
presented it changes the view into a sea tile instead of a ship tile.

## Ship.cs
A Ship has all the details about itself. For example the shipname,
size, number of hits taken and the location. Its able to add tiles,
remove, hits taken and if its deployed and destroyed.

## ShipName.cs
The names of all the ships in the game

## Tile.cs
Tile knows its location on the grid, if it is a ship and if it has been 
shot before

## TileView.cs
The values that are visable for a given tile.

## AIOption.cs
The different AI levels.

## AIPlayer.cs
The AIPlayer is a type of player. It can readonly deploy ships, it also has the
functionality to generate coordinates and shoot at tiles

## AttackResult.cs
AttackResult gives the result after a shot has been made.

## BattleShipsGame.cs
The BattleShipsGame controls a big part of the game. It will add the two players
to the game and make sure that both players ships are all deployed before starting the game.
It also allows players to shoot and swap turns between player. It will also check if players

## Direction.cs
The direction the ship can be oriented.

## ISeaGrid.cs

The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

## Player.cs
Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

## ResultOfAttack.cs
The result of an attack

## SeaGrid.cs
The SeaGrid is the grid upon which the ships are deployed.

## GameResources.cs
Loads all the games resources

## GameState.cs
The GameStates represent the state of the Battleships game play.
This is used to control the actions and view displayed to
the player.

## HighScoreController.cs
Controls displaying and collecting high score data.

## MenuController.cs
The menu controller handles the drawing and user interactions
from the menus in the game. These include the main menu, game
menu and the settings menu.

## UtilityFunctions.cs
This includes a number of utility methods for
drawing and interacting with the Mouse.

## DeploymentController.cs
The DeploymentController controls the players actions
 during the deployment phase.

## DiscoveryController.cs
The battle phase is handled by the DiscoveryController.

## EndingGameController.cs
The EndingGameController is responsible for managing the interactions at the end

## GameController.cs
The GameController is responsible for controlling the game,
managing user input, and displaying the current state of the

## GameLogic.cs
Opens the window, opens the resources and includes all the logic of the game




## Deploy.jpg
Image of black grid and ships to the side ready to be deployed

##arial.ttf: 
Used for the End of Game Prompts. Also used on the Splash screen regarding the resources been loaded.
##cour.ttf:
Used for the Highscore table and ingame message.
##ffaccess.ttf: 
Used for the Menu Font.
##maven_pro_regular.ttf: 
Unused.

##deploy_button_hl.png: 
This Image is used to highlight which ship is selected when placing the ships on the grid.
##deploy_dir_button_horiz.png: 
When selected, ships will be placed horizontally on the grid.
##deploy_dir_button_vert.png: 
When selected, ships will be placed vertically on the grid.
##deploy_play_button.png: 
When pressed, the game will start.
##deploy_randomize_button.png: 
When selected, all ships on the grid will be placed randomly.
##discover.jpg: 
Used as the playing field/grid for the game. 
##explosion.png: 
Unused at the moment. Will be used to represent ships being destroyed.
##fdFile.png: 
Currently Unused.
##fdFolder.png: 
Currently Unused
##FileDialog_Active.png: 
Currently Unused.
##FileDialog_Background.png: 
Currently Unused.
##FileDialog_Inactive.png: 
Currently Unused.
##FileDialog_Scroll.png: 
Currently Unused.
##FileDialog_ScrollSmall.png: 
Currently Unused.
##loader_empty.png: 
Used on the SwinGame Splash screen. Appears when resources are being loaded.
##loader_full.png: 
Used on the SwinGame Splash screen. Appears when resources are being loaded.
##main_page.jpg: 
Main Menu, First screen to be seen after the splash screen.
##ship_deploy_horiz_1.png: 
Horizontal version of the Tug Boat sprite
##ship_deploy_horiz_2.png: 
Horizontal version of the Submarine Sprite
##ship_deploy_horiz_3.png: 
Horizontal version of the Destroyer Sprite
##ship_deploy_horiz_4.png: 
Horizontal version of the Battleship Sprite
##ship_deploy_horiz_5.png: 
Horizontal version of the Aircraft Carrier sprite
##ship_deploy_vert_1.png: 
Vertical version of the Tug Boat sprite
##ship_deploy_vert_2.png: 
Vertical version of the Submarine Sprite
##ship_deploy_vert_3.png: 
Vertical version of the Destroyer Sprite
##ship_deploy_vert_4.png: 
Vertical version of the Battleship Sprite
##ship_deploy_vert_5.png: 
Vertical version of the Aircraft Carrier sprite

##splash.png: 
Currently Unused. Should be used if the player misses a shot.
##SplashBack.png: 
Background for the SwinGame Splash screen.
##Swinburne.jpg: 
Unused Swinburne University Logo
##SwinGameAni.jpg: 
Animation for the SwinGame Logo
##SwinGameAni.png: 
Currently Unused. Older Animation for the SwinGame Logo

##error.wav: 
Plays when the player makes an invalid selection / action.
##hit.wav: 
Plays when a battleship on either side is hit.
##horrordrone.mp3: 
Used for the background music of the game.
##lose.wav: 
Plays when the player loses the game.
##sink.wav: 
Plays whenever a battleship on either side sinks.
##SwinGameStart.ogg: 
Current SwinGame Intro audio.
##SwinGameStart.wav: 
Older SwinGame Splashscreen Audio. Unused.
##watershot.wav: 
Plays if either player hits nothing.
##winner.wav: 
Plays if the Player wins the game.
