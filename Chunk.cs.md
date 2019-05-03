A Chunk is a collection of Tiles. A Chunk can be thought of as a sub-manager to the World object: The World object contains many Chunks, and each Chunk contains a collection of Tiles.

By default, each Chunk holds a 10x10 collection of Tiles, but this can be changed.

## Functions

- `void onTileTypeChanged(Tile tile)`
	- Sets the SpriteRenderer's `sprite` property to the proper Tile sprite from the SpriteManager.
- `public Sprite getTileSprite(Tile tile)`
	- Returns the tile sprite if it exists, or null if it does not exist.
- `Tile[,] getTiles()`
  - getTiles returns an Array containing the Tile objects from the specified Chunk.
- `void setTiles(Tile[,] chunk)`
  - setTiles uses an Array of Tiles to set the type of all Tiles in a Chunk.

