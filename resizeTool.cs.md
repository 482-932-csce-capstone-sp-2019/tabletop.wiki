## Class Variables
- `bool isSelecting = false`
- `Vector3 mousePosition1`
- `static Texture2D _selectionTexture`
- `public GameObject importedMap`
- `public GameObject confirmation`
- `private float scale`

## Functions
- `Update()`
	- Update checks for mouse input. If it detects input, it saves the location and begins selecting. Selection is ended whenever the user lets go of the mouse button.  
- `public static Texture2D selectionTexture`
	- This defines the texture that is drawn on the screen so that the user can see the area that they are selecting.
- `public static void DrawScreenRect( Rect rect, Color color )`
	- Takes a rectangle `rect` with the color `color`, and draws it on the screen.
- `public static void DrawScreenRectBorder( Rect rect, float thickness, Color color )`
	- Draws the border of the rectangle. This is accomplished by calling DrawScreenRect four times, once for each side of the rectangle. 
- `public static Rect GetScreenRect( Vector3 screenPosition1, Vector3 screenPosition2 )`
	- Create a rectangle defined by two screen positions which represent opposite corners.
- `void OnGUI()`
	- OnGUI calls GetScreenRect, DrawScreenRect, and DrawScreenRectBorder to show the user the area they are selecting. It then determines the ratio for how much the image should be scaled up/down.
- `public static Bounds GetWorldBounds( Camera camera, Vector3 screenPosition1, Vector3 screenPosition2 )`
	- 
- `public float getSelectionDiagonal()`

- `public void confirm()`
	- Turns selection off and calls scaleImage.
- `public void scaleImage()`
	- Transforms the image according to `scale` along the x and y axes.
- `public void cancel()`
	- Turns selection off and resets `scale`.
