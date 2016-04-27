This page describes how to set up the text editor, along with some other important topics.

## Table of Contents
* [Getting the Text Archive](https://github.com/Sage-of-Mirrors/WPFTextEditor/wiki/Getting-Started#getting-the-text-archive)
* [Replacing the Text Archive](https://github.com/Sage-of-Mirrors/WPFTextEditor/wiki/Getting-Started#replacing-the-text-archive)
* [Message IDs](https://github.com/Sage-of-Mirrors/WPFTextEditor/wiki/Getting-Started#message-ids)

## Getting the Text Archive

To begin editing *The Wind Waker*'s text, we first need access to the archive containing its text. This is **bmgres.arc**, which is found in the game's filesystem at **res/msg/bmgres.arc**. In order to extract it, a copy of the game in ISO format and a program called GCRebuilder are required. GCRebuilder can be downloaded [here](http://www.romhacking.net/utilities/619/).

Begin by opening *The Wind Waker* with GCRebuilder. Upon doing so, GCRebuilder should look like this:

![Should look like this](http://i.imgur.com/LwKa63I.png)

Expand the folder named "res", then the folder called "msg". bmgres.arc will be inside msg:

![it's here](http://i.imgur.com/jIXHFqa.png)

Right-click on bmgres.arc, and select "Export..." Save it to a convenient place, and open the archive with the text editor. That is all there is to it. Happy text editing!

## Replacing the Text Archive

When *The Wind Waker*'s text has been edited and is ready to be placed back into the game, open the game once more with GCRebuilder. Navigate back to bmgres.arc in the tree, like above, but this time right-click and select "Import...". Navigate to the edited archive and hit OK. Once that is done, the edited text will be displayed in-game.

If GCRebuilder refuses to import the edited archive, showing the message "File to import is too large", this means that the edited archive is larger in size than the original. There are two ways to resolve this issue:

**Compress the archive.** In the text editor's tool bar, go to Options -> Compress on Save. Make sure it is selected, and save the edited text archive again. When the editor finishes, the archive will be compressed, reducing its file size drastically. It should now import into the ISO with GCRebuilder without an error message.

**Rebuild the ISO.** To do this, go to the top of the tree in GCRebuilder and right click on the disc icon that says "root." Click "Export...", find a place to save the folder to, hit OK, and wait for the program to finish. 

Once it is done, copy the edited archive and navigate to the res/msg folder in the extracted root on the hard drive. Paste the edited archive here. If the edited archive has the same name as the original bmgres.arc, then copy it over the original when prompted. Otherwise, delete the original and rename the edited archive to bmgres.arc.

Back in GCRebuilder, close the ISO if it is still open. In the tool bar, go to Root -> Open... and open the extracted root folder. Once it is open in GCRebuilder, go to Root -> Save... and find a place to save the new ISO once it is built. With this done, go to Root -> Rebuild. GCRebuilder will build a new ISO. When it is finished, the new ISO will be the same as the old one, but with the edited bmgres.arc instead of the original.


## Message IDs

Every message in the [BMG](https://github.com/Sage-of-Mirrors/WPFTextEditor/wiki/BMG-(Message-Bank)) file is assigned a unique ID number. The game uses this number to look up messages whenever it needs to, such as when the player reads a sign or when a character begins to speak. Related messages typically have sequential IDs. Some message IDs are not used by any message, for unknown reasons. When the text editor adds a new message to the list, it will search for the highest ID in the list, add one to it, and assign that new ID to the new message.

While the editor allows for the deletion of messages, it is inadvisable to delete any messages that the player may come across normally. Without a message that has the ID the game is searching for, it may crash or cause unwanted behavior.