![](https://i.imgur.com/w6lzXQf.png)

Currently this editor is quite new, however i have been hard at work trying to make it very stable. Wii U and Switch layouts are supported and should save perfectly fine. Bclyt and brlyt are both planned and will open (but currently saving for those is not supported yet).

Requirements:
 * this tool.
 * A PC with OpenGL. Older versions should work. 

To start with, what can this do so far? 
* Edit properties
* Convert between versions and endianness
* Preview layouts. Can preview with textures however keep in mind, material rendering is very wip.

To start lets edit properties. Here we have a tree, and a property grid. 
![](https://i.imgur.com/PFLFPpN.png)

What each section does
* Quick Access: We have a quick access to easily access to multiple UI elements.
* File Settings controls the version and other properties when saved.
* Textures is a list of textures used by the layout.
* Fonts is a list of font files used by the layout.
* Materials is how the UI will be rendered. Picture boxes and window panels currently use these.
* The root items are how the UI is structured. These are by multiple panes/panels, and can be grouped. 
These can be picture boxes, text boxes, normal panels (null panes), and also part panels. I will go over each one later.

Lets start with material editing.

## Material Editing:

![](https://i.imgur.com/jMFdmJn.png)

Materials have a black color, and a white color They basically blend these colors together, so white will influence the color received more, or black depending on the type. These should display fine within the editor.

Select the color with the drop down arrow. This will open the color selector.

![](https://i.imgur.com/S71Gg2Q.png)

The color is on the top. The alpha color is below. And both combined is at the bottom.
You can have it whatever you want, simply move the color picker around and sliders.

## Panel Editing:

Panels is the base of every UI element. These make up rectangles, and can be moved around, rotated, and resized within the property window. Adjusting parent elements will affect it's children, like this rotating all the elements.

![](https://i.imgur.com/ZHyuoBJ.png)

When selecting a pane, you will get a selection box which can move the edges around and resize it. Selecting the center of it will allow the mouse to move it around. 

![](blob:https://imgur.com/09e941c9-0928-4520-9038-21c0f8d1db02)

![](https://i.imgur.com/vB6gSP2.gif)

Tips:
* Rotation is in degrees.
* You can right click and hide a pane. Ctrl + H also will do the same.
* You can delete with the "Del" key.
* You can Ctrl + Z to undo.
* You can Ctrl + R to redo.

## Saving

For saving, simply File - Save. This will apply the changes if the file was opened in an archive, or to the file itself. If you have opened it in a sarc file, you will want to close the editor and save the sarc file in the toolbox itself. This will be changed with a proper save export dialog soon.
