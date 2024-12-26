## CE - GRM Studio (Assets)
#### Description: 
Contains all my personal terrain configs and owned assets. 


### CE_GRMSA_EuropeWorld

#### Description: 
Contains config and source-code for my European terrains

#### Assets Provided:
- CE_Europe
  - Base worldName, is the parent CfgWorlds class.

- CE_UK
  - UK themed CfgWorlds type
  - Contains UK themed assets/roads/weather

#### Addons Required:
```
"CE_MAIN",
"CE_GRMSA_Surfaces",
"CE_GRMSA_Objects",
"CE_GRMSA_Markers"
```

### CE_GRMSA_AmericaWorld

#### Description: 
Contains config and source-code for my American terrains

#### Assets Provided:
- CE_America
  - Base worldName is the parent CfgWorlds class (The following inherit from this)

- CE_AmericaGeneric
  - Generic, American themed CfgWorlds type.

- CE_AmericaTropical
  - Florida Keys themed CfgWorlds type.

- CE_AmericaArid
  - Arizona / New Mexico themed CfgWorlds type.

- CE_AmericaSwamp
  -  New Orleans themed CfgWorlds type.

#### Addons Required:
```
"CE_MAIN",
"CE_GRMSA_Surfaces",
"CE_GRMSA_Objects",
"CE_GRMSA_Markers",
"CE_GRMSLR_Master",     <--- For The American Buildings / Objects included
"Bro_FtPolk",           <--- Project America - Objects
"Bro_Objects",          <--- Project America - Objects
"WBG_objects",          <--- Project America - Objects
"cnd_propspack"         <--- Project America - Objects
```

Project America - Objects: [Mod Download Link](https://steamcommunity.com/workshop/filedetails/?id=2873450351)

#### Permissions Obtained:
Project America (@warbirdguy1) for the Limestone worldData (Lighting, Weather, Clutter etc)  <br>
![Link](https://i.gyazo.com/355f1ed5e8064c4747c4ee8f5cef7951.png)  <br>

### CE_GRMSA_Surfaces

#### Description: 
Contains CfgSurfaces and textures files, soley to be used in terrains. 

#### Addons Required:
```
"CE_MAIN",
"A3_Map_Data",
"A3_Map_Malden"
```

### CE_GRMSA_Markers

#### Description: 
Contains CfgLocationTypes and texture files, primarily to be used in terrains. 

#### Assets Provided:
- CEloc_Helipad
  - Is a Helipad / LZ Marker  <br>
  ![Link](https://i.imgur.com/hhvCLau.png)  <br>
  - Appears in BLUFOR Blue.

- CEloc_HeliService
  - Is a Helicopter Servicing Area Marker  <br>
  ![Link](https://i.imgur.com/cBDOtas.png) <br>
  - Appears in White (As Shown In Image).

- CEloc_Hospital
  - Is a Hospital marker  <br>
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
  - Ideal for use of Ranges.
  - Also ha

- CE_GRMSA_Objects_%% (200m/300m/400m/500m/600m/700m/800m/900m)
  - As Above, but for each range upto 900m. 

- CE_BasicMilHangar
  - Basic Military Hangar (Steel)

#### Addons Required:
```
"CE_MAIN"
```
