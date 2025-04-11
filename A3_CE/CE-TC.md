## CE - Terrains (Core)
#### Description: 
Contains all my personal terrain configs and owned assets. <br>
This mod is published under my [APL-ND licence](https://github.com/Eagle-Studios/CE_Mods/blob/main/LicenseStrict.md) <br>

### Terrain Configs
For info on my Terrain Configs, you need to view the seperate pages dedicated to them:
- [UK Terrains](CE-TC-UK)
- [American Terrains](CE-TC-US)
- [American (Tropical) Terrains](CE-TC-USTrop)
- [Middle Eastern Terrains](CE-TC-ME)
- [European Terrains](CE-TC-EU)
- [Winter (Base) Terrains](CE-TC-Snow)
- [African Terrains](CE-TC-Africa)


### CE_Objects
For info on my Objects pbo, you need to view the seperate page dedicated to it:
[CE_Objects](CE-TC-Objects)

### CE_Structures
For info on my Structures pbo, you need to view the seperate page dedicated to it:
[CE_Structures](CE-TC-Structures)

### CE_Structures
For info on my Structures pbo, you need to view the seperate page dedicated to it:
[CE_Structures](CE-TC-Structures)

### CE_GroundSurfaces

#### Description: 
Contains surface texture files, soley to be used in terrains. <br>
Filepaths for surfaces can be found at [Filepaths](CE-FilepathReferences) <br>

#### Addons Required:
```
"CE_MAIN",
"A3_Map_Data",
"A3_Map_Data_Exp",
"A3_Map_Malden"
```

#### Permissions Obtained:
Surface Textures have come from a variety of sources, the mods below have been some of the sources:
- [Scottish Highlands](https://steamcommunity.com/workshop/filedetails/?id=2214384530).
- [Libertad](CE-TLAL).
- [Northern Takistan](https://steamcommunity.com/sharedfiles/filedetails/?id=2829330653).
- [Anizay](https://steamcommunity.com/sharedfiles/filedetails/?id=1537973181).
- [Lybor](https://steamcommunity.com/sharedfiles/filedetails/?id=3013515917).

### CE_RoadSurfaces

#### Description: 
Contains road texture files, soley to be used in terrains. <br>
Filepaths for roads can be found at [Filepaths](CE-FilepathReferences) <br>

#### Addons Required:
```
"CE_MAIN",
"A3_Map_Data",
"A3_Map_Data_Exp",
"A3_Map_Malden"
```

#### Permissions Obtained:
Road Textures have come from a variety of sources, the mods below have been some of the sources:
- [Scottish Highlands](https://steamcommunity.com/workshop/filedetails/?id=2214384530).
- [Anizay](https://steamcommunity.com/sharedfiles/filedetails/?id=1537973181).
- [Lybor](https://steamcommunity.com/sharedfiles/filedetails/?id=3013515917).

### CE_Markers

#### Description: 
Contains CfgLocationTypes and texture files, primarily to be used in terrains. 

#### RscMapControl Assets Provided:
- CE_Helipad
 - Is a Helipad / LZ Marker Icon for NamedProperties. <br>
 ![Link](https://i.imgur.com/hhvCLau.png) <br>

- CE_HeliService
 - Is a Helicopter Servicing Area Icon for NamedProperties. <br>
 ![Link](https://i.imgur.com/cBDOtas.png) <br>

#### CfgLocationTypes Assets Provided:

- CEloc_MinorLocation
 - Inherits from VegetationFir
  - Does not have a texture/marker. 
  - Copies the style of text & size of text.
  ![Link](https://i.imgur.com/ZSarvOG.jpeg)

- CEloc_ImportantLocation
  - Inherits from CEloc_MinorLocation
  - Instead uses Black text colour.
  ![Link](https://i.imgur.com/4QWiGOw.jpeg)

- CEloc_MinorWaterway
  - Inherits from NameMarine
  - Used for smaller waterways/bayous/streams, and as such has less importance over other markers.
  ![Link](https://i.imgur.com/2zPjouV.jpeg)

- CEloc_Strategic
  - Uses Strategic LocationType Config but changes text colour to be Purple-Greyish.
  ![Link](https://i.imgur.com/p74NoLq.jpeg)

- CEloc_Airport
  - Uses Airport LocationType Config but changes text colour to be Dark-Purple.
  ![Link](https://i.imgur.com/8BgpSIB.jpeg)

- CEloc_Industrial
  - Uses NameLocal LocationType Config but changes text colour to be Grey-ish.
  ![Link](https://i.imgur.com/QvEFpUF.jpeg)
#### Addons Required:
```
"CE_MAIN",
"A3_UI_F"
```