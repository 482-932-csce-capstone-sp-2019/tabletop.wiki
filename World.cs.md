# World.cs

The World class is the most important class in the codebase. It handles the whole world’s behavior in the map editor.

## Structs

- `public struct saveFile`
  - Fields:
    - `List<playerLocation> players`
    - `List<serializableChunk> map`
  - This struct is used for serializing map data, which is done in order to save/load maps to/from binary files. The struct contains two Lists. The `players` list is built of `playerLocation` structs, and the `map` list is built of `serializableChunk` structs, which are described below.
- `public struct serializableChunk`
  - Fields:
    - `int x, y, size`
    - `Tile[,] tiles`
  - This struct uses the `x`, `y`, and `size` fields to store the position and size of a Chunk, and the `tiles` field is an Array of Tiles which holds the different Tiles that comprise the Chunk.
- `public struct playerLocation`
  - Fields:
    - `int id, x, y`
  - This struct uses the `x` and `y` fields to store a player’s position, and the `id` field specifies which player the struct is referencing.

## Unity Functions

The `Awake`, `Start`, and `Update` functions are special Unity functions. Thorough documentation is provided by Unity:

- [Awake](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html)
  - Awake is called when the script instance is being loaded.
- [Start](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Start.html)
  - Start is called on the frame when a script is enabled just before any of the Update methods are called the first time. In this case, Start creates five player objects and adds them to the World.
- [Update](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html)
  - Update is called every frame, if the MonoBehaviour is enabled.
- [LateUpdate](https://docs.unity3d.com/ScriptReference/MonoBehaviour.LateUpdate.html)
  - LateUpdate is called every frame after all Update functions have been called.

## Functions

- `Vector3 getCenterPoint()`
  - getCenterPoint returns the center of the positions of the player objects.
- `void FindChunksToLoad()`
  - FindChunksToLoad creates Chunks based on the camera position by calling the `CreateChunkAt` function.
- `void CreateChunkAt(int x, int y)`
  - CreateChunkAt creates a new Chunk at position (x, y) if one at the same position does not already exist in the `activeMap` dictionary.
- `void DeleteChunks()`
  - DeleteChunks deletes all Chunks in the activeMap Dictionary.
- `Chunk getChunkAt(int x, int y)`
  - getChunkAt returns the Chunk at position (x, y).
- `public void buildSelection()`
  - buildSelection iterates through all tiles in tileHighlightMap and calls setTileType on them.
- `public void createTileHighlightAt(int x, int y)`
  - This function creates GameObjects that highlight the proper tiles to show that they have been selected. The object is then added to the tileHighlightMap variable for later use.
- `public void deleteTileHighlightAt(int x, int y)`
  - deleteTileHighlightAt deletes the highlight from a tile at position (x, y).
- `public void deleteAllTileHighlights()`
  - deleteAllTileHighlights iterates through tileHighlightMap and destroys each GameObject and clears the map.  
- `Tile getTileAt(int x, int y)`
  - getTileAt returns the Tile at position (x, y).
- `Tile getTileAt(float x, float y)`
  - getTileAt returns the Tile at position (x, y). This functions the same as the function above, but takes x and y as floats instead of ints.
- `public void unselectUnit()`
  - unselectUnit unselects the selected Unit.
- `public void moveUnit(Tile start, Tile end)`
  - moveUnit moves a Unit from a starting position to a final position, represented by Tiles start and end, respectively.
- `public void toggleBuildMode()`
  - toggleBuildMode toggles Build Mode on and off.
- `public void setTileType(string type)`
  - setTileType sets the type of the selected Tile to the selected tile type in Build Mode.
- `public void load()`
  - load loads a game state from a binary file.
- `public void save()`
  - save saves a game state to a binary file