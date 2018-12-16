So now we have our szs and a good idea of the map you want to replace, we need to export some materials. (editing manually will give issues from shaders). Now you can open models and under materials folder, export from any map you'd like.

For choosing the right one can come down to trial and error. Sometimes some will have wrong colors or even crash. For this tutorial i will be using the original ExCubeColor mat. I will try to make a full list of presets for easy use soon!

Now you want to clear any textures you don't want. You can goto embedded files - textures and right click and "Clear"

![](https://i.imgur.com/v34aLue.png)

Now for importing our model. Goto the models folder and right click it and "Replace Model"

![](https://i.imgur.com/gUWW3I9.png)

Select your model (.dae, .fbx, or .obj) from the last page you exported. You will get a menu.

![](https://i.imgur.com/zLHwbcI.png)

The tool will try to pick the best settings automatically. These should be good. All you need is to select the material option (in red) then open your exported .bfmat. Now don't worry about it applying to all your models as we can replace individual ones later if needed. 

![](https://i.imgur.com/dm4iHg1.png)

So we got our model. What about textures?

Well the tool will automatically apply textures set from your 3D program to map to your model. All you need is to import them. Goto embedded files - textures and right click it, then "Import Texture"

For your texture you can import as png, jpg, tga,dds, etc. For importing cubemaps those must be in DDS format with proper 6 faces. Photoshop has ways to export these from layers to DDS. Select it and it should import and show correctly in the program. 

(Note these colors over the plane are vertex colors)!
![](https://i.imgur.com/B3M2U5z.png)

All you have to do now is right click your .szs in the objectlist and save it. You have successfully imported a model! 

[Here for placing in game](https://github.com/KillzXGaming/Switch-Toolbox/wiki/Making-a-SMO-Level-With-Odyssey-Editor)

[Here for materials](https://github.com/KillzXGaming/Switch-Toolbox/wiki/Material-Editing)
