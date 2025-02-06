## CE - Terrains (Core)
#### Description: 
Contains all my personal terrain configs and owned assets. <br>
This mod is published under my [APL-ND licence](https://github.com/Eagle-Studios/CE_Mods/blob/main/LicenseStrict.md) <br>


### CE_GRMSA_EuropeWorld

#### Description: 
Contains config and source-code for my European terrains

#### Assets Provided:
- CE_Europe
 - Base worldName, is the parent CfgWorlds class.

- CE_UK
 - UK themed CfgWorlds type
 - Contains UK worldData

#### Addons Required:
```
"CE_MAIN",
"A3_Map_Data",
"CE_GRMSA_Surfaces",
"CE_GRMSA_Markers",
"CE_GRMSA_Objects"
```

### CE_GRMSA_AmericaWorld

#### Description: 
Contains config and source-code for my American terrains

#### Assets Provided:
- CE_America
 - Base worldName is the parent CfgWorlds class (The following inherit from this)

- CE_AmericaGeneric
 - Generic, American themed CfgWorlds type. [Lat/Long Location](https://geohack.toolforge.org/geohack.php?pagename=Heiskell,_Tennessee&params=36_04_54_N_84_03_14_W_region:US-TN_type:city)
 - Uses Pine Trees as its default Tree Type "t_pinussylvestris"
  - [Port Lavaca, Texas](CE-GRM-Lavaca)

- CE_AmericaTropical
 - Florida Keys themed CfgWorlds type. [Lat/Long Location](https://geohack.toolforge.org/geohack.php?pagename=Monroe_County,_Florida&params=24.71_N_81.43_W_type:adm2nd_region:US-FL_source:UScensus1990)

- CE_AmericaArid
 - Arizona / New Mexico themed CfgWorlds type. [Lat/Long Location](https://geohack.toolforge.org/geohack.php?pagename=Dilkon,_Arizona&params=35_23_4_N_110_19_8_W_region:US_type:city)

- CE_AmericaSwamp
 - New Orleans themed CfgWorlds type. [Lat/Long Location](https://geohack.toolforge.org/geohack.php?pagename=Lafitte,_Louisiana&params=29_40_39_N_90_06_19_W_type:city(1014)_region:US-LA)

#### Addons Required:
```
"A3_Map_Data",
"A3_Map_Stratis",
"CE_MAIN",
"CE_GRMSA_Surfaces",
"CE_GRMSA_Markers",
"CE_GRMSA_Objects"
"CE_GRMSLR_Master",   <--- For The American Buildings / Objects included
```

Invidual Terrains may require the use of additional mods, such like: 
- Project America - Objects
[Mod Download Link](https://steamcommunity.com/workshop/filedetails/?id=2873450351) <br>

#### Permissions Obtained:
Project America (@warbirdguy1) for the Limestone worldData (Lighting, Weather, Clutter etc) <br>
![Link](https://i.gyazo.com/355f1ed5e8064c4747c4ee8f5cef7951.png) <br>

### CE_GRMSA_Surfaces

#### Description: 
Contains surface & road texture files, soley to be used in terrains. <br>
Clutter has been mostly excluded, due to how GRM Studio handle surfaces and clutter (Makes them world/terrain specific). <br>

#### Addons Required:
```
"CE_MAIN",
"A3_Map_Data",
"A3_Map_Data_Exp",
"A3_Map_Malden"
```

#### Permissions Obtained:
Scottish Highlands Terrain (@bigjilm) for the Corran textures and RVMATs.
[Libertad](CE-TLAL) for the Surface Textures

### CE_GRMSA_Surfaces_Decals

#### Description: 
Within CE_GRMSA_Surfaces, there is also a config for Decals. This primarily adds terrain specific decals.

#### Assets Provided:
- CE_GRMSA_RunwayHeading_28
  - Is literally just a '28' styled with ICAO Font, coloured in ICAO approved yellow. 

#### Addons Required:
```
"CE_MAIN",
"CE_GRMSA_Surfaces",
"CE_GRMSA_Objects"
```
### CE_GRMSA_Markers

#### Description: 
Contains CfgLocationTypes and texture files, primarily to be used in terrains. 

#### Assets Provided:
- CEloc_Helipad
 - Is a Helipad / LZ Marker <br>
 ![Link](https://i.imgur.com/hhvCLau.png) <br>
 - Appears in BLUFOR Blue.

- CEloc_HeliService
 - Is a Helicopter Servicing Area Marker <br>
 ![Link](https://i.imgur.com/cBDOtas.png) <br>
 - Appears in White (As Shown In Image).

- CEloc_Hospital
 - Is a Hospital marker <br>
 ![Link](https://i.imgur.com/16bKHTA.png) <br>
 - Appears in Back and White (As Shown In Image).

- CEloc_MinorLocation
 - Inherits from VegetationFir
  - Does not have a texture/marker. 
  - Copies the style of text & size of text. 


#### Addons Required:
```
"CE_MAIN",
"A3_UI_F"
```

### CE_GRMSA_Objects

#### Description: 
Contains Personally Created (Or Bought) assets.

#### Assets Provided:
- CE_GRMSA_Objects_100m
 - Big Billboard with 100m written on it
 - Ideal for use on Shooting Ranges.

- CE_GRMSA_Objects_%% (200m/300m/400m/500m/600m/700m/800m/900m)
 - As Above, but for each range upto 900m. 

- [UserTexturePack](https://steamcommunity.com/sharedfiles/filedetails/?id=2230748647)
 - I have expanded this to include rotated p3ds that function as surface decals

#### Addons Required:
```
"CE_MAIN"
```
