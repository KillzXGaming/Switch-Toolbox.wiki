A light map can give off lighting similar to my Wario Colosseum track. These are used in Splatoon and Mario Kart 8, and many more. 

![](https://files.gamebanana.com/img/ss/wips/5cb6698aaa7c6.jpg)

These maps are quite simple. You have the light color for the rgb data. Then alpha controls fading/intensity.
The process is mostly the same from our ambient occlusion tutorial so feel free to skip to the bake options below if you know all of this.

First lets start by making our second UV map.

![](https://camo.githubusercontent.com/950b41d8ffa4712db0b7072c66868c8892fb8c93/68747470733a2f2f692e696d6775722e636f6d2f355645414e70732e706e67)

Press the tab key to go into edit mode, and press U and Smart UV project.

![](https://camo.githubusercontent.com/4343b0fac08d3d7014c7acb42ac7a44d14debb4e/68747470733a2f2f692e696d6775722e636f6d2f453758794c6a542e706e67)

Then set the Island Margin to 0.05. You can make it larger if necessary but smaller can give a larger area for the islands.

![](https://camo.githubusercontent.com/1230f75bb7e4a80000cc11c5a2d340886d61d51f/68747470733a2f2f692e696d6775722e636f6d2f6d53736a7871392e706e67)

This is to give our UVs some space for the baking process. You may need to experiment with unwrapping more later depending on your model.

Now lets check our UVs. Make sure that UV that was added before is selected. Now drag the window on the right to create our UV window.

Like [this](https://i.imgur.com/GOHfbFN.mp4)

So now we can see our UVs. We want to now add a texture to bake on

![](https://camo.githubusercontent.com/72fa8bee34b6219f16278cebac9c2a6e31a1d93c/68747470733a2f2f692e696d6775722e636f6d2f326970586574662e706e67)

For the settings window, the width and height can be important as a higher size can give better quality but be slower at baking. For now we will keep it this size. We can resize it to be smaller later if we need to for in game.

Before we begin baking, make sure to hide any models you don't want as i have done here (one we want to show is in blue)

![](https://camo.githubusercontent.com/86f8092d30d851d684832c3182e33b1feb47c25a/68747470733a2f2f692e696d6775722e636f6d2f704f6b614b73352e706e67)



## Bake with lights : Option 1

To create these, simply setup a scene with lights using Shift + A and Lamps. For this tutorial i will be using points. Make sure you are in material view for previewing. 

![](https://i.imgur.com/oDr3lM2.png)

Uncheck "Specular" option. Change the color to whatever you want.

![](https://i.imgur.com/7xv3tXO.png) 


Now to begin our baking process. Go ahead to the camera tab and use the "Full Render". 

![](https://i.imgur.com/OYRw8oI.png)

Press the bake button. This will now bake the lights to the texture! While they may seem very basic, mario kart 8's also are quite simple. You don't need to worry much about detail.

![](https://i.imgur.com/zHfMGgN.png)

Now save the texture once you think it's ready.

![](https://i.imgur.com/GTE1y1z.png)

For fading use a program like paint dot net or some other image editor.
Make your image black and white/grayscale. 

![](https://i.imgur.com/ojIJGhW.png)

Adjust the brightness and contrast for the intensity you want.

![](https://i.imgur.com/sAbk8Sp.png)

Save this as a separate image. You will need to combine both after.




## Bake with vertex colors : Option 2

