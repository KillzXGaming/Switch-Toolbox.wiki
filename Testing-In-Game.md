For this part you need to know how to load mods. I will only go over LayeredFS however both yuzu, and SXOS should be able to load them fine!

For starters you need either [SDFiles](https://github.com/AtlasNX/Kosmos/releases) or [Amosphere](https://github.com/Atmosphere-NX/Atmosphere/releases). Follow the instructions on their pages to install them.

Now you want to add mods. Mods will be located in atmosphere\titles\0100000000010000\romfs on your SD card (for LayeredFS). Create all these folders and make a new one called "ObjectData" which stores all the game objects/models. Add your.szs and it should load fine. 

![](https://i.imgur.com/5xjCZpB.png)

Now booting into RCM and loading your mods. [First you need to make sure you are not on a patched uint (from the recent months)](https://gbatemp.net/threads/switch-informations-by-serial-number-read-the-first-post-before-asking-questions.481215/). Then boot into RCM and run a payload. There are many in depth tutorials online for this!