![Main program image](http://i.imgur.com/ibozh1r.png)

This page describes the interface of the text editor and what each field represents.

## Message Panel
![Message panel image](http://i.imgur.com/N933Q7X.png)

* **Search Box** This allows the messages to be filtered by the text they contain or other search parameters. The three methods of searching are:
  * **Text Search** Any string can be searched for by entering it in this box. For example, entering Orca will display all the messages that contain the string "Orca".
  * **Message ID Search** Entering "msgid:" followed by a message ID will display the message that that ID, if it exists. For example, msgid:20 will search for a message with an ID of 20. This is useful for looking up the messages that are referred to by their ID by the game.
  * **Item ID Search** Entering "itemid:" followed by the item ID will display all the messages that use the specified item ID in their Item ID field. For example, itemid:80 will search for all the messages that use the item ID of 80, the empty bottle. A list of all items and IDs in *The Wind Waker* can be found [here](http://wiki.cloudmodding.com/tww/Item_ID_Table).

* **Message Panel** The currently loaded list of messages will be displayed here.

* **Add and Delete Buttons** These allow the addition and deletion of messages from the list. The Add button adds messages, and the Delete button removes the currently selected message.

## Textbox Options
![Textbox Options Image](http://i.imgur.com/acAWfEC.png)

* **Box Type** The type of background the text is displayed on. Information about the available types can be found [here](https://github.com/Sage-of-Mirrors/WPFTextEditor/wiki/textbox-information#box-type).

* **Box Position** The position of the textbox on the screen. These options represent pre-defined locations on-screen, and these definitions are explained [here](https://github.com/Sage-of-Mirrors/WPFTextEditor/wiki/textbox-information#box-position).

* **Initial Draw Type** The draw type that the textbox begins to draw with. Information on the available draw types can be found [here](https://github.com/Sage-of-Mirrors/WPFTextEditor/wiki/Draw-Types).

* **Lines per Box** The maximum number of lines of text that are displayed in a textbox at one time.

* **Item ID** The ID of the item whose image is displayed in the textbox. The Box Type must be Item_Get for the image to be displayed.

## Misc.
![Misc Image](http://i.imgur.com/tKCVSA5.png)

* **Unknown1** The purpose of this is unknown. It seems to be either 0 or 1 (rendered as false and true in the textbox), and it appears to be true whenever an item image is displayed.

* **Initial Sound** The sound to play when the text begins to draw.

* **Initial Camera** The behavior of the camera when the text begins to draw.

* **Initial Animation** The animation for the speaker to play when the text begins to draw.

* **Item Price** When a message provides a Yes/No option for buying or selling an item, this field determines how much the item is actually worth. Note that this is independent of the text within the editor textbox. Changing this value does not change the price displayed on-screen.

* **Next Message** Under certain circumstances, likely hardcoded ones, this holds the ID of the next message to display. Changing this to anything other than 0 does not cause the messages to become linked.

* **Unknown4** The purpose of this is unknown. The value is typically 96/0x60, but certain kinds of messages have other values. It is possible that it was an identifier for message types when *The Wind Waker* was in development.

## Editor Textbox
![Editor textbox image](http://i.imgur.com/fgRFuU6.png)

The editor textbox displays the selected message's string data. It comes with a context menu (available via right-click) that has the typical options (cut, copy, and paste) in addition to [control tag](https://github.com/Sage-of-Mirrors/WPFTextEditor/wiki/Control-Tags) insertion options.