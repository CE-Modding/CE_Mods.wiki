## CE - Terrains (Core-Winter)
#### Description: 
Contains my (base) Winter terrain config <br>
This mod is published under my [ADPL-SA](https://github.com/Eagle-Studios/CE_Mods/blob/main/License%2BDayz.md) <br>


### CE_AmericaWorld

#### Description: 
Contains base config and source-code for my Winter/Cold Climate based terrains & it's dependencies.

#### Assets Provided:
- CE_WinterGeneric
 - Base worldName is the parent CfgWorlds class (Other terrains may inherit from this)
  - Contains 2 special hpps which can be added to terrains to add additional snowy spice
    - #include "\CE_WinterGeneric\ace-weather.hpp"
      - Adds proper cold ACE weather stats
		- #include "\CE_WinterGeneric\VTF_Lybor_CfgWorldData.hpp"
      - Adds Lybors' Cold Weather stats (You dont need Lybor!)

#### Addons Required:
```
"A3_Map_Data",
"CE_MAIN",
"CE_GroundSurfaces",
"CE_RoadSurfaces",
"CE_Markers",
"CE_Objects",
"CE_Structures"
"A3_Map_Enoch",
"A3_Data_F_ParticleEffects",
"A3_Sounds_F",
"A3_Sounds_F_Exp",
"A3_Sounds_F_Enoch"
```

#### Permissions Obtained:
Lybor for their APL-SA meaning the worldData (Lighting, Weather, Clutter etc) & Textures can be used with this credit! <br>
![Link](https://steamcommunity.com/sharedfiles/filedetails/?id=3013515917&searchtext=winter) <br>
![Link](https://i.gyazo.com/0da81495192139635f8998d8e895be8a.png) <br>