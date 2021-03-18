# Welcome to the TranquilSean's Single Screen Game wiki!

## CONCEPT
![Sketch](https://media.discordapp.net/attachments/822187451237400588/822188625848041502/20210318_192329.jpg?width=452&height=676)

With the level being confined in one screen I wanted to use caves and surface areas to create a vertical level and try create as much space as possible, 

The player starts in a cave and must climb/jump out of it. There are Wind/elevators to help player ascend some higher jumps. Water under  floating platforms to catch the player if the fall. After getting to surface the player can explore left or right, going left lead to a dead end but it looks nice and the right leads to an underground room full of gold/loot with and door to exit the level.

 
## WHITEBOX
![White Box](https://media.discordapp.net/attachments/822187451237400588/822189460896088114/WhiteBox.png?width=720&height=451)

With a TileGrid, assets taken from Unity Store and the prefabs created in class I mapped out a simple layout to the level, changing a bits from my original sketch/idea.

**Red Boxes** are the Area Effectors that function as elevators.

**Blue Boxes** are Buoyancy Effectors that will let player float, avoid fall damage.

## DESIGN
### Character Sprite:
![Character](https://media.discordapp.net/attachments/822187451237400588/822194300146024468/CharacterSprite.png) ![Enemy Sprite](https://media.discordapp.net/attachments/822187451237400588/822194883238297691/Enemy.png)

I used my art from Design Practice for the Sprites of the Player and Enemies. 

![Level with SpriteSheet](https://cdn.discordapp.com/attachments/822187451237400588/822199282525798430/unknown.png)

The level up and running with the basics scripts in tutorials.
* Inputs Controls & Script (Didn't use Mouse to control player because when with control menu I had left click set to exit menu)
>  * A = Left
>  * D = Right
>  * P = Pause
>  * F = Shoot (Doesn't work as intended)
>  * SPACE = Jump

* Movement Script
* AI Enemy Patrolling
* Player Combat

## CINEMACHINE

I create 4 cameras.
1. Single Screen Camera. (shows whole level)
2. Camera to Follow Player. (zoom in view of player with a deadzone and confined to level borders)
3. Camera for Water/Platform Area. (Zoomed out view to make the platform jumps easier)
4. Camera for Button Cave Area. (helps show a trigger event)

![Cinemachine in Unity](https://media.discordapp.net/attachments/822187451237400588/822214170765164584/unknown.png)

Each area was activate with a box collider and Cinemachine trigger Script that switches from one camera to another. I also used Cinemachine Trigger Scripts to
* a button in game that when the player collides with it, the sprite changes from red to green, ON/OFF, and a barricade is remove to allow access to a once closed off area.
* Display End Screen

## UI & MENU

![Menu](https://media.discordapp.net/attachments/822187451237400588/822240779464474634/unknown.png)![PAUSE](https://media.discordapp.net/attachments/822187451237400588/822240611448913931/unknown.png)![CONTROLS](https://media.discordapp.net/attachments/822187451237400588/822215058779930654/unknown.png)![GameOVER](https://cdn.discordapp.com/attachments/822187451237400588/822240325933203487/unknown.png)



## PLAYTESTING & FEEDBACK

## FINAL EDITS

## CREDITS

Assets: [Sum Studio's Pixel Tiles For Side Scroller](https://assetstore.unity.com/packages/2d/textures-materials/tiles/pixel-tiles-for-side-scroller-141838)
