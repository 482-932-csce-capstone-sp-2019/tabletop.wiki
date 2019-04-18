A Chunk is a collection of Tiles. A Chunk can be thought of as a sub-manager to the World object: The World object contains many Chunks, and each Chunk contains a collection of Tiles.

By default, each Chunk holds a 10x10 collection of Tiles, but this can be changed.

- `Tile[,] getTiles()`
  - getTiles returns an Array containing the Tile objects from the specified Chunk.
- `void setTiles(Tile[,] chunk)`
  - setTiles uses an Array of Tiles to set the type of all Tiles in a Chunk.
