## Class Variables
- `bool isSelecting = false`
- `Vector3 mousePosition1`
- `static Texture2D _selectionTexture`
- `public GameObject importedMap
- `public GameObject confirmation`
- `private float scale`

## Functions
- `Update()`

- `public static Texture2D selectionTexture`

- `public static void DrawScreenRect( Rect rect, Color color )`

- `public static void DrawScreenRectBorder( Rect rect, float thickness, Color color )`

- `public static Rect GetScreenRect( Vector3 screenPosition1, Vector3 screenPosition2 )`

- `void OnGUI()`

- `public static Bounds GetWorldBounds( Camera camera, Vector3 screenPosition1, Vector3 screenPosition2 )`

- `public float getSelectionDiagonal()`

- `public void confirm()`

- `public void scaleImage()`

- `public void cancel()`