## Class Variables
- `Sprite m_Sprite`
- `private GameObject grid`
- `private GameObject UI`
- `public GameObject instructions`

## Functions
- `Start()`
	- Start finds the Grid Overlay and the UI game objects.
- `public void loadImage()`
	- loadImage allows the user to open a file system dialog to choose a file to load. The function then converts the image to a Sprite using IMG2Sprite.LoadNewSprite,  and calls resizeMode to scale it.
- `public void resizeMode()`
	- resizeMode is for resizing a preloaded image. In many cases, users might like to import a map from an outside source. With maps made for RPGs, they will often include gridlines. This function is for scaling the image to line up with our app's grid overlay. The function turns off the UI and grid overlay, and shows instructions for how to scale the image. It turns off the CameraHandler and enables the resizeTool.
- `public void confirm()`
	- confirm reverses the setup operations from resizeMode: it turns the UI and grid overlay back on, removes the instructions, turns off the resizeTool and reenables the CameraHandler.
