The FileIO class handles saving and loading of maps and images.

## Functions
- `public void loadSelectedFilename()`
  - loadSelectedFilename loads the file from either the `saves/` or `maps/` directory, depending on if the selected file is a previously created map from the editor, or an preexisting map image.
- `void getFiles(string type)`
	- getFiles gets all of the filenames of valid files existing in the `saves/` or `maps/` directories. Valid save files end with the `.dat` extension, while valid files in `maps/` end with either `.png` or `.jpg`.
- `public void setSaveSelection(bool status)`
	- setSaveSelection sets the text of the input field to the selected filename.
- `public void populate(string type)`
	- Populates the list with options for each file available to load.
- `public void populateSaveMenu()`
	- Popultes the list with options for each save file available to overwrite.
- `public void saveFile()`
	- Takes the given filename from the input field and calls `World.save` on the current World state.
- `public void clearGameObjects()`
	- Destroys each GameObject present in `createdListObjects`.
