This script loads all Terrain sprites into a dropdown menu.

## Functions
- `Start()`
  - The Start method clears the dropdown of any existing options. It then loads the proper tilesheets, which are then iterated through to populate the dropdown with one option for each terrain option. The terrain sprites are sorted by size before being added to the dropdown.
- `dropdownValueChanged(Dropdown change)`
	- dropdownValueChanged runs whenever the user selects a different option from the dropdown menu. This function changes the string on the dropdown to the name of the new option and sets the World's terrain accordingly.
