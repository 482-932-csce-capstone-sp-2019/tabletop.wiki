## Functions

- `Awake()`
	- Instantiates a Dictionary of Sprites and calls loadSprites.
- `public Sprite getSprite(Tile tile)`
	- Returns the specified tile sprite, and checks neighboring tiles to determine which sprite to use (if the tile supports conditional rendering based on neighbors).
- `public Sprite getSprite(string name)`
	- Returns the specified sprite using the name as the identifier rather than the sprite itself. 
- `void loadSprites()`
	- Loads sprites from all the different tilesheets.
