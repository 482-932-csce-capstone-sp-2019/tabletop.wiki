This file describes the behavior of the game when in Build Mode. Build
mode is for creating and editing maps.

## Class Variables

- `bool isSelecting = false`
- `Vector3 mousePosition1`
- `static Texture2D _selection Texture`
- `public GameObject worldGO`
- `private World world`

## Class Methods

- `void Start()`
  - Instantiates the class variable `world` to the current World.

- `void Update()`
  - [Update](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html) is a special Unity function that runs once per frame. In this context, Update works to process user input and figure out what to do with it.
- `public static Texture2D selectionTexture`
  - selectionTexture does something (TODO: write this one)
- `public static void DrawScreenRect(Rect rect, Color color)`
  - DrawScreenRect draws the selection area on the screen.
- `public static void DrawScreenRectBorder(Rect rect, float thickness, Color color)`
  - DrawScreenRectBorder draws the border of the selection area.
- `public static Rect GetScreenRect(Vector3 screenPosition1, Vector3 screenPosition2)`
  - GetScreenRect returns the Rectangle defined by the bounds of the screen.
- `void OnGUI()`
  - Calls `GetScreenRect`, `DrawScreenRect` and `DrawScreenRectBorder` if `isSelecting` is true, using all of the helper methods to draw the rectangle.
- `public static Bounds GetViewportBounds(Camera camera, Vector3 screenPosition1, Vector3 screenPosition2)`
  - TODO: let Ryan explain
- `public bool IsWithinSelectionBounds(Tile tile)`
	- TODO: let Ryan explain
