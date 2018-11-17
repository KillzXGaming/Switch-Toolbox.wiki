I made this process quite simple. First you want any 3D modeling program. 3DS max, blender, etc any works fine!
Import the model or make whatever you want to import. For this i will do a simple plane and sphere.

![](https://i.imgur.com/Yk5FxKB.png)

For scaling I compared it to Mario's body model for Mario Odyssey. In terms of size this is a cube x 50 in scale (2.698 meters in height). Other games may vary however so i do suggest importing a bfres from either [this](https://github.com/KillzXGaming/io_scene_bfres) blender script or [3DS Max script](https://www.vg-resource.com/thread-29836.html) from RTB.

Now materials. For these if you are making a new model, make sure it has a material! 

![](https://i.imgur.com/fuGC5FY.png)

And goto the textures tab and add in a texture! For this i'm only going to use one texture map (diffuse)

![](https://i.imgur.com/UJr6Ybx.jpg)

Lastly i want to show vertex colors. This is the technique used for shading in SMO. You can paint in blender many details or just normal colors. 3DS Max also has a vertex color modifer if you want to use that. 

![](https://i.imgur.com/pIVJRTV.png)

More advanced usage will be gone over in another page. This is the basics after all. 

Now export your model. I suggest .dae format as it supports the most features.
This tutorial will lean towards SMO but it's the same process.

Open the toolbox. File - Open and select the .szs in ObjectData you'd like to replace. In this case, for SMO, you will need to choose very carefully as some maps cannot be replaced. Currently `SkyWorldCloudBonusExStep000 .szs` works pretty well for a custom map. In the file if you click the .bfres it should appear. (Note it may not show on old Open GL versions, you can however still edit just fine)

![](https://i.imgur.com/cKG8JQu.png)

In the object tree you may have many options. Models will store the model. Embedded files will store texture (BNTX) files. I will go in depth with each section on each page. 

![](https://i.imgur.com/TvxsmDB.png)

[Next Page](https://github.com/KillzXGaming/Switch-Toolbox/wiki/Static-Model-Importing-:-Adding-Model-Ingame!)