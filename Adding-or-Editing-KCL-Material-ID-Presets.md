KCL collision files use material IDs to apply certain effects to the model of the collision. This can be lava, water, road, particle effects, sounds, and alot more varied options. These IDs are done per game and must be determined by testing out what numbers cause what in game. 

![](https://i.imgur.com/iqYVOoW.png)

![](https://i.imgur.com/KokdpOZ.png)

Each game has their own set of presets. You can add additional games by making a new .json file located in the "KclMaterialPresets" folder.

![](https://i.imgur.com/R4YyY6q.png)

A very simple base for this file can be copied here


```json
{
  "GameTitle": "ANewGame",
  "PrismThickness": 30.0,
  "SphereRadius": 25.0,
  "Comments": "",
  "MaterialPresets": {
  }
}
```


The settings for PrismThickness and SphereRadius can be ignored. These are only necessary for specific games.
The GameTitle is what the title of the game you are editing. This will show up in the preset tab.

To add a material entry simply format like this.

```json
"NumberID": "EffectHere",
```


Example:

![](https://i.imgur.com/pU9w3VY.png)

![](https://i.imgur.com/nTpYE0O.png)