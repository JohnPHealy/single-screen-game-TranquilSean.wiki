## SCRIPTS
Basics scripts used from tutorials.
* Inputs Controls & Script.
* Movement Script.
* AI Enemy Patrolling.
* Player Combat.
* GameManager.


I implemented a **Coin Collection** script from another tutorial , that added 10 points to the score with every coin. _But it was created outside the script folder and every time I moved it into folder it would duplicate. I left were it was because it was working, but I would like to know what was causing it to duplicate._ 

## CINEMACHINE

I create 4 cameras.
1. Single Screen Camera. (shows whole level)
2. Camera to Follow Player. (zoom in view of player with a dead zone and confined to level borders)
3. Camera for Water/Platform Area. (Zoomed out view to make the platform jumps easier)
4. Camera for Button Cave Area. (helps show a trigger event)

![Cinemachine in Unity](https://media.discordapp.net/attachments/822187451237400588/822214170765164584/unknown.png)

Each area was activate with a box collider and Cinemachine trigger Script that switches from one camera to another. I also used Cinemachine Trigger Scripts to
* Make a button in game that when the player collides with it, the sprite changes from red to green, ON/OFF, and remove a barricade to allow access to a once closed off area.
* Display End Screen

## UI & MENU

In UI I created:
* Pause Menu.
* Control Menu. 
* End Screen.
* Score Counter for collected and enemies killed.


![Menu](https://media.discordapp.net/attachments/822187451237400588/822240779464474634/unknown.png)

Game begins in a menu for the player with 2 options
* **PLAY:** > Un-pauses the game,  removes menu and allows player to move. 
* **CONTROLS:**  > Control opens a sub menu shown below.

![CONTROLS](https://media.discordapp.net/attachments/822187451237400588/822215058779930654/unknown.png)

The control sub menu pops up to the side of the screen and display the game's controls. To exit/remove menu players can click on the **'X'** button in top left corner.

![PAUSE](https://media.discordapp.net/attachments/822187451237400588/822240611448913931/unknown.png)

Players can press **'P'** during the game and a third option to respawn back at checkpoint or starting area appears.

![GameOVER](https://cdn.discordapp.com/attachments/822187451237400588/822240325933203487/unknown.png)

The "Game Over" menu appears at when player reaches the end goal/exit. _I would of like to restart game, but in my attempts the enemies and collectables would not respawn and because of how I coded the players checkpoint. Players would start in wrong area._
