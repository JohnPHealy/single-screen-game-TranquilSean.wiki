## CONCEPT
![Sketch](https://media.discordapp.net/attachments/822187451237400588/822188625848041502/20210318_192329.jpg?width=452&height=676)

With the level being confined in one screen I wanted to use caves and surface areas to create a vertical level and try create as much space as possible, 
## WHITEBOX
![White Box](https://media.discordapp.net/attachments/822187451237400588/822189460896088114/WhiteBox.png?width=720&height=451)

With the prefabs created in class, a TileGrid and assets taken from Unity Store. I mapped out a simple layout to the level, changing a bits from my original sketch/idea.

**Red Boxes** are the Area Effectors that function as elevators.

**Blue Boxes** are Buoyancy Effectors that will let player float, avoid fall damage.

## DESIGN
### Character Sprite:
![Character](https://media.discordapp.net/attachments/822187451237400588/822194300146024468/CharacterSprite.png) ![Enemy Sprite](https://media.discordapp.net/attachments/822187451237400588/822194883238297691/Enemy.png)

I used my _art_ from Design Practice for Player and Enemies sprites and the background.

![Level with SpriteSheet](https://cdn.discordapp.com/attachments/822187451237400588/822199282525798430/unknown.png)

The player starts in bottom left cave and must climb/jump out of it. There are Wind/elevators to help player ascend some higher jumps. Water under floating platforms to catch the player if the fall. After getting to surface the player can explore left or right, going left lead to a dead end but it looks nice and the right leads to an underground room full of gold/loot with and door to exit the level.

To flesh out the level I used multiply TileGrids:
* Level; Basic level blocks.
* Platforms; for my platform areas that had the Platform Effector
* Background; Reduced the shade of tiles to make cave wall and distant grass/tree areas
* BackgroundArt; To place addition decorative tiles from Asset Pack.

![TileGrids list](https://cdn.discordapp.com/attachments/822187451237400588/822276533884289064/unknown.png)

### Updated Level Design and Layout

![Level Complete](https://cdn.discordapp.com/attachments/822187451237400588/822189481687777320/FINAL_LEVEL.png)

Changed the Platforms.

Added Coins.

Added Decorative Tiles.

Added Exit & End Screen.

