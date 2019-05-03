## Class Variables

- `public enum Type`
  - This enum contains all of the different types that a Tile can have.
- `public Type type`
  - contains the current Type of a single Tile instance.
- `public int x, y, z` 
  - These describe the coordinate position of a Tile. This is represented as three-dimensional since we are using Unity 3D.
- `public bool isWalkable`
- `public bool unit`

## Functions

- `public Tile[] getNeighbors(bool diagonals = false)`
	- Returns an Array containing all of the neighbors of a Tile.
- `public Tile(int x, int y, int z)`
  - This is the default constructor for the Tile class. It sets the coordinates to those passed to the constructor, sets `isWalkable` to true, `unit` to false, and `type` to be grass.
- `public Tile deepCopy()`
	- Creates a copy of a Tile.
- `public void setTileType(Tile.Type type)`
	- TODO
- `public void registerTileTypeChanged(Action<Tile> callback)`
	- TODO
