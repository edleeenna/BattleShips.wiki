## AIHardPlayer.vb
AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship
is not destroyed it will shoot the other way. Ship still not destroyed, then
the AI knows it has hit multiple ships. Then will try to destoy all around tiles
that have been hit.

## AIMediumPlayer.vb
The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship
if it has found a ship

## SeaGridAdapter.vb
The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is
presented it changes the view into a sea tile instead of a ship tile.

## Ship.vb
A Ship has all the details about itself. For example the shipname,
size, number of hits taken and the location. Its able to add tiles,
remove, hits taken and if its deployed and destroyed.

## ShipName.vb
The names of all the ships in the game

## Tile.vb
Tile knows its location on the grid, if it is a ship and if it has been 
shot before

## TileView.vb
The values that are visable for a given tile.

## AIOption.vb
The different AI levels.

## AIPlayer.vb
The AIPlayer is a type of player. It can readonly deploy ships, it also has the
functionality to generate coordinates and shoot at tiles

## AttackResult.vb
AttackResult gives the result after a shot has been made.

## BattleShipsGame.vb
The BattleShipsGame controls a big part of the game. It will add the two players
to the game and make sure that both players ships are all deployed before starting the game.
It also allows players to shoot and swap turns between player. It will also check if players

## Direction.vb
The direction the ship can be oriented.

## ISeaGrid.vb

The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

## Player.vb
Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

## ResultOfAttack.vb
The result of an attack

## SeaGrid.vb
The SeaGrid is the grid upon which the ships are deployed.

## Deploy.jpg
Image of black grid and ships to the side ready to be deployed

