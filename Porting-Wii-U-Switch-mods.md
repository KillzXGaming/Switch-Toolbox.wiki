This will be a guide to port all currently supported formats. This includes KCL, Byaml, bflyt, bflan, ptcl and bfres. 

# BFRES

For this format you can port over models, textures, skeletal animations, and material animations. 

## Auto Conversion (Option 1)

For **Breath Of The Wild only atm**, you can automatically convert bfres [with this tool](https://github.com/KillzXGaming/BfresPlatformConverter/releases/).

## Manual Conversion (Option 2)

## Requirements
 BFRES files of BOTH the mod and the switch bfres. 

For this guide you want both the Wii U and switch bfres files.

![](https://i.imgur.com/Ksa575R.png)

## Models

**Note this tutorial is not suited for things that use custom materials (ie custom maps). Materials will need to be redone manually.**

Open the bfres that has your mod in it.

Right click the model and export it as dae or optionally the model folder and export all for all models.

![](https://i.imgur.com/i6CQ665.png)

Open the bfres you want to convert to and replace it instead.

![](https://i.imgur.com/s6bExQt.png)

Default settings is fine. click Ok.

![](https://i.imgur.com/2e4YdtD.png)

Uncheck materials as we will use original ones.

![](https://i.imgur.com/4vd5c4z.png)

Check all of these

![](https://i.imgur.com/c9dQf7r.png)

Now continue to the texture guide for textures.

![](https://i.imgur.com/gEJ8Pod.png)

**File - save to save your changes.**

## Textures

Open your mod, right click the textures folder and export all.

![](https://i.imgur.com/wz3AzMP.png)

Select DDS and put this in a new folder.

![](https://i.imgur.com/WI3LsM3.png)

On your other bfres, right click the texture folder and replace all (from folder). This will swap all textures if the names match.

![](https://i.imgur.com/GedxU3c.png)

Alternatively you can clear the folder, and import instead and select all the textures you want (will allow additional textures if used).

![](https://i.imgur.com/cmP6Hxt.png)

**File - save to save your changes.**

# BYAML

![](https://i.imgur.com/bSuPatx.png)

Simply go to Tools - BYAML and select your option.
- Big Endian = Wii U
- Little Endian = Switch/3DS

# KCL

Open your kcl mod, and right click it. 
Click the Big Endian mode. If it's checked, it's for Wii U, else disable it for Switch.

![](https://i.imgur.com/xRgycio.png)

**File - save to save your changes.**

## BFLYT

This does not require to have the opposite platform file you are converting to, however you do need to know the settings.

![](https://i.imgur.com/mCkUHOV.png)

Use Big Endian 
- true = Wii U
- false = Switch

You want to edit both the endian and the version to match the platform/game you are using. 

**File - save to save your changes.**

# Q & A

- Will you make a tool to auto convert BFRES?

No plans at this time. Implementing this is difficult due to the many changes made to materials and shaders. Converters would need to be game specific. Things that could bypass this would be text files listing ways to convert parts of data (ie render states and render info, and adding params). This may be looked into further but i cannot promise anything.