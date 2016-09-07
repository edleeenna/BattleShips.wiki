# BattleShips

* **The DeploymentController controls the players actions during the deployment phase.**
 * Handles user input for the Deployment phase of the game.
 * Involves selecting the ships, deloying ships, changing the direction of the ships to add, randomising deployment, end then ending deployment
 * The user has clicked somewhere on the screen, check if its is a deployment and deploy the current ship if that is the case.
 * If the click is in the grid it deploys to the selected location with the indicated direction
 * Draws the deployment screen showing the field and the ships that the player can deploy.
 * Gets the ship that the mouse is currently over in the selection panel.
 * The ship selected or none

* **The battle phase is handled by the DiscoveryController.**
 * Handles input during the discovery phase of the game.
 * Escape opens the game menu. Clicking the mouse will attack a location.
 * Attack the location that the mouse if over.
 * Draws the game during the attack phase.

* **The EndingGameController is responsible for managing the interactions at the end of a game.**
 * Draw the end of the game screen, shows the win/lose state
 * Handle the input during the end of the game. Any interaction will result in it reading in the highsSwinGame.

* **The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.**