The games use binary codes called "control codes" to modify the text as it draws. When rendered in the editor, these codes are known as **control tags**. The are signaled by the escape character '\\\' followed by opening and closing chevrons, the < and > symbols.

The context menu for the message textbox, opened by right-clicking the textbox, has options for easy insertion of control tags.

## Table of Contents
* [\\\<animation:x\>](https://github.com/Sage-of-Mirrors/WindWakerTextEditor/wiki/control-tags#animationx)
* [\\\<camera:x\>](https://github.com/Sage-of-Mirrors/WindWakerTextEditor/wiki/control-tags#camerax)
* [\\\<color:x\>](https://github.com/Sage-of-Mirrors/WindWakerTextEditor/wiki/control-tags#colorx)
* [\\\<icon:x\>](https://github.com/Sage-of-Mirrors/WindWakerTextEditor/wiki/control-tags#iconx)
* [\\\<player\>](https://github.com/Sage-of-Mirrors/WindWakerTextEditor/wiki/control-tags#player)
* [\\\<sound:x\>](https://github.com/Sage-of-Mirrors/WindWakerTextEditor/wiki/control-tags#soundx)
* [\\\<wait:x\>](https://github.com/Sage-of-Mirrors/WindWakerTextEditor/wiki/control-tags#waitx)
* [\\\<wait+dismiss:x\>](https://github.com/Sage-of-Mirrors/WindWakerTextEditor/wiki/control-tags#waitdismissx)
* [\\\<wait+dismiss (prompt):x\>](https://github.com/Sage-of-Mirrors/WindWakerTextEditor/wiki/control-tags#waitdismiss-promptx)
* [Others](https://github.com/Sage-of-Mirrors/WindWakerTextEditor/wiki/control-tags#others)

## \\\<animation:x\>
This tag causes the speaking character to perform an animation. X is likely the index or the ID of the animation to play.

This is the control tag version of the Initial Animation field.

## \\\<camera:x\>
This tag causes the camera view to shift. The x value here is unclear. It might be a preset value to tell the camera to focus on a certain character or Link.

This is the control tag version of the Initial Camera field.

## \\\<color:x\>
This tag changes the color of the text. X is the index of a color from the [BMC](https://github.com/Sage-of-Mirrors/WindWakerTextEditor/wiki/BMC-(Color-Bank)) file.

The default colors in *The Wind Waker* are described below.

| Index | Color |
| ----- | ----- |
|     0 | White |
|     1 | Red   |
|     2 | Green |
|     3 | Blue  |
|     4 | Yellow|
|     5 | Cyan  |
|     6 | Magenta |
|     7 | Gray  |
|     8 | Orange|

## \\\<icon:x\>
This tag inserts an image into the text at the location of the tag. Here, x is the image to show. Most of the images are related to the controller (face buttons, control stick, C-stick, D-pad), but there are three other images - a heart, a music note, and the target starburst icon.

## \\\<player\>
This inserts the name of the currently loaded file, effectively the player's name, into the text. If a map is loaded without loading a file first, as via the debug map select, the name defaults to Link.

## \\\<sound:x\>
This tag causes a sound to play when it is encountered in the text. The x value is probably the ID of the sound to play.

This is the control tag version of the Initial Sound field.

## \\\<wait:x\>
This causes the text to stop drawing for x amount of time. The units that x represents are unknown.

## \\\<wait+dismiss:x\>
This is usually used at the end of a textbox, and causes the box to wait for x amount of time before closing itself. The player cannot manually close the textbox before time is up.

## \\\<wait+dismiss (prompt):x\>
This tag is similar to \<wait+dismiss:x\>. However, here the player is able to manually close the textbox before the specified amount of time has passed.

## Others
There are other control tags that are for more specific purposes. These include minigame scores and times, as well as the player's current bomb and arrow capacity.