Welcome to the Code-Generator-List-Maker wiki!

This is a small program to help out hosts of raid dens on Pokemon Sword & Shield.
Generates a code which can be copied to clipboard with the click of a button, code comes in a text format "Code is XXXX" and can be changed into bold and/or italic using checkboxes (these are for Discord only as most hosts prefer hosting over there).
The text is also saved into a text document each time it is generated, so streamers can also use it by simply adding a source to their scene and reading the contents of that file (OBS used as reference here, don't know how other streaming programs go about it).

Next to the code generator is a list maker one can use to simply and quickly finish up a list of who will be entering the raid. Has simple options of adding and deleting usernames as well as clearing the whole list.
The list also comes with a button that allows for the whole list to be saved onto a text file. This was implemented because hosts tend to only let a limited amount of people enter and don't want the same people entering each time. Saved list will be overridden if one presses the button again, so if you wish to keep the previous lists, please rename the file.
Program needs JDK to run.

Any and every feedback is welcomed. If you have any suggestions I'd love to hear them.

***

**Update January 5th 2020:**

- You will now be able to enter your switch friend code and save it onto a file or copy it to your clipboard. By saving your friend code, it will remain there even after closing the application. 

***

**Update January 4th 2020:**


- Implemented checkbox for not allowing users to re-enter the list. When checked, will give a message if one tries to enter a username that is on the save file.

- "Save List to file" button no longer overrides the file each time it is pressed, instead it checks if the names currently on the list already are on the file, if a name is then it won't save it again. So the saved list can now be used to keep track of who already has been in your raid in combination with the checkbox.

- A name that is on the list can't be added. This was added to avoid confusion if a host mistakenly tries entering the same name twice.

- Implemented a "Copy list" button that will copy the current list onto the clipboard with line breaks already included. Specially helpful when one likes to post the list to let people know if they have made the cut.

- Entering the username and pressing the Enter-key will now be as if you've pressed the "Add" button.

- Names disappear from the username text field after being added to the list.

***