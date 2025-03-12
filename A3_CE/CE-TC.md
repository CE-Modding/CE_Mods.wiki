## CE - Terrains (Core)
#### Description: 
Contains all my personal terrain configs and owned assets. <br>
This mod is published under my [APL-ND licence](https://github.com/Eagle-Studios/CE_Mods/blob/main/LicenseStrict.md) <br>


### CE_EuropeWorld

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
"CE_GroundSurfaces",
"CE_RoadSurfaces",
"CE_Markers",
"CE_Objects"
```

### CE_EuropeWorld_Winter

#### Description: 
Contains config and source-code for my European (Winter) terrains

#### Assets Provided:
- CE_EuropeWinter
 - Base worldName, is the parent CfgWorlds class.

- CE_WinterNorway
 - Winter themed CfgWorlds type
 - Contains Norway worldData

#### Addons Required:
```
"CE_MAIN",
"A3_Map_Data",
"CE_GroundSurfaces",
"CE_RoadSurfaces",
"CE_Markers",
"CE_Objects"
```

### CE_AmericaWorld

#### Description: 
Contains config and source-code for my American terrains

#### Assets Provided:
- CE_America
 - Base worldName is the parent CfgWorlds class (The following inherit from this)

- CE_AmericaGeneric
  - Generic, American themed CfgWorlds type. [Lat/Long Location](https://geohack.toolforge.org/geohack.php?pagename=Heiskell,_Tennessee&params=36_04_54_N_84_03_14_W_region:US-TN_type:city)
  - Uses Pine Trees as its default Tree Type "t_pinussylvestris"
    -Examples: [Port Lavaca, Texas](CE-GRM-Lavaca)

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
"CE_GroundSurfaces",
"CE_RoadSurfaces",
"CE_Markers",
"CE_Objects"
"CE_TA_Master"   <--- For The American Buildings / Objects included
```

Invidual Terrains may require the use of additional mods, such like: 
- Project America - Objects
[Mod Download Link](https://steamcommunity.com/workshop/filedetails/?id=2873450351) <br>

#### Permissions Obtained:
Project America (@warbirdguy1) for the Limestone worldData (Lighting, Weather, Clutter etc) <br>
![Link](https://i.gyazo.com/355f1ed5e8064c4747c4ee8f5cef7951.png) <br>

### CE_MiddleEastWorld

#### Description: 
Contains config and source-code for my Middle Eastern terrains

#### Assets Provided:
- CE_MiddleEastWorld
 - Base worldName is the parent CfgWorlds class (The following inherit from this)

- CE_Afghan
  - Afghan themed CfgWorlds type. [Lat/Long Location](https://geohack.toolforge.org/geohack.php?params=34_31_18_N_69_10_50_E)

#### Addons Required:
```
"A3_Map_Data",
"CE_MAIN",
"CE_GroundSurfaces",
"CE_RoadSurfaces",
"CE_Markers",
"CE_Objects",
"CE_Structures"
```

#### Permissions Obtained:
Anizay (APL-SA) for the Middle Eastern worldData (Lighting, Weather, Clutter etc) <br>
![Link](https://i.gyazo.com/c0fa8809b98aacd9de18089e2a15253b.png) <br>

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

### CE_Markers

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

### CE_Objects

#### Description: 
Contains Personally Created (Or Bought) assets.

#### Addons Required:
```
"CE_MAIN"
```
### CE_Objects_UserTexturePack (Config within CE_Objects)

#### Description: 
Contains blank user texture files.

#### Assets Provided:
- [UserTexturePack](https://steamcommunity.com/sharedfiles/filedetails/?id=2230748647)
 - I have expanded this to include rotated p3ds that function as surface decals.

### CE_Objects_FiringRanges (Config within CE_Objects)

#### Description: 
Contains textures for Firing Ranges.

#### Assets Provided:
- CE_Objects_XXXm
 - Has 100m/200m/300m/400m/500m/600m/700m/800m/900m boards.
 - Uses the Big Billboard as a base. <br>
Filepaths for the images can be found at [Filepaths](CE-FilepathReferences) <br>
![Link](https://i.gyazo.com/bf2f0cd4b97d182388c91f9f202734f5.jpg) <br>

### CE_Objects_AirportAssets

#### Description: 
Contains various Airport assets.

#### Assets Provided:
  - High Level Lights
    - CE_Airport_Lights_HighLevel_Floodlight_Off
      - Is just the vanilla Airport lamp but with some tweaks
    - CE_Airport_Lights_HighLevel_Floodlight_On
      - Is just the vanilla Airport lamp but with some tweaks
    - CE_Airport_Lights_HighLevel_Halogen_Off
      - Is just the vanilla Halogen lamp but with some tweaks
    - CE_Airport_Lights_HighLevel_Halogen_On
      - Is just the vanilla Halogen lamp but with some tweaks

  - Runway Lights
    - CE_Airport_Lights_EdgeLight_White
      - Is just the vanilla Edge Light but with some tweaks

  - Taxiway Lights
    - CE_Airport_Lights_EdgeLight_Blue
      - Is just the vanilla Edge Light (Blue) but with some tweaks

  - Medium Intensity Lights
    "intensity=30;"
    - CE_Airport_Lights_Inset_Green
      - Is just the vanilla Flush Light (Green) but with some tweaks
    - CE_Airport_Lights_Inset_Red
      - Is just the vanilla Flush Light (Red) but with some tweaks
    - CE_Airport_Lights_Inset_Yellow
      - Is just the vanilla Flush Light (Yellow) but with some tweaks

  - High Intensity Lights
    "intensity=1000;"
    - CE_Airport_Lights_Inset_Green_Bright
      - Is the same as CE_Airport_Lights_Inset_Green but with much more intensive light.
    - CE_Airport_Lights_Inset_Red_Bright
      - Is the same as CE_Airport_Lights_Inset_Red but with much more intensive light.
    - CE_Airport_Lights_Inset_Yellow_Bright
      - Is the same as CE_Airport_Lights_Inset_Yellow but with much more intensive light.

  - Precision Approach Path Indicator Lights
    - CE_Airport_Lights_PAPI_FL
      - Would be positioned Far Left, so the name now shows
      - Is the same as vanilla PAPI_1 but with some tweaks
    - CE_Airport_Lights_PAPI_ML
      - Would be positioned Middle Left, so the name now shows
      - Is the same as vanilla PAPI_2 but with some tweaks
    - CE_Airport_Lights_PAPI_MR
      - Would be positioned Middle Right, so the name now shows
      - Is the same as vanilla PAPI_3 but with some tweaks
    - CE_Airport_Lights_PAPI_FR
      - Would be positioned Far Right, so the name now shows
      - Is the same as vanilla PAPI_4 but with some tweaks

### CE_Objects_AirportRibbedConcrete (Config within CE_Objects)

#### Description: 
Contains various Ribbed Concrete Airport surface assets. <br>
![Link](https://i.gyazo.com/f001acd378c0f374651d9bd7930be91f.jpg) <br>
  - These will look like CUP assets because they use the same source material (Arma 2 Op Arrowhead) source material.
    - You can access the sources here: [Arma Licensed Data Packages](https://www.bohemia.net/community/licenses/licensed-data-packages)

#### Assets Provided:
- Aprons (Beton in Arma bc Czech)
  - CE_AirportRibbedConcrete_Apron_Left
  - CE_AirportRibbedConcrete_Apron
  - CE_AirportRibbedConcrete_Apron_Right
  - CE_AirportRibbedConcrete_Apron_Box

- Runways (Dráha in Arma bc Czech)
  - CE_AirportRibbedConcrete_Runway_Long
  - CE_AirportRibbedConcrete_Runway_Short
  - CE_AirportRibbedConcrete_Runway_Skidmarks_Aiming
  - CE_AirportRibbedConcrete_Runway_Skidmarks_Middle
  - CE_AirportRibbedConcrete_Runway_Skidmarks_Touchdown
  - CE_AirportRibbedConcrete_Runway_End_Threshold_Blank
    - This texture can be manipulated via hiddenSelectionsTextures in order to add a custom runway heading. See [Hidden Selections](CE-HiddenSelections) for more information
    - Make sure you add a custom class, instead of overwriting the _Blank class!

- Taxiways (Pojezdová aka 'Poj' in Arma bc Czech)
  - CE_AirportRibbedConcrete_Taxiway_End
  - CE_AirportRibbedConcrete_Taxiway_Left_End
  - CE_AirportRibbedConcrete_Taxiway_Left_Turn
  - CE_AirportRibbedConcrete_Taxiway_Long
  - CE_AirportRibbedConcrete_Taxiway_Medium
  - CE_AirportRibbedConcrete_Taxiway_Right_End
  - CE_AirportRibbedConcrete_Taxiway_Right_Turn
  - CE_AirportRibbedConcrete_Taxiway_Short
  - CE_AirportRibbedConcrete_Taxiway_Tcross_Turn
  - CE_AirportRibbedConcrete_Taxiway_HoldPosition
  - CE_AirportRibbedConcrete_Taxiway_ILSHoldPosition

### CE_Objects_AirportAsphalt (Config within CE_Objects)

#### Description: 
Contains various Asphalt Airport surface assets. <br>
![Link](https://i.gyazo.com/4a0e7efdefaadc71f4fe79c97417da9d.jpg) <br>
Provides the same as CE_Objects_AirportRibbedConcrete but with Asphalt surfaces. <br>
Also provides the same ability to manipulate the Threshold heading texture. <br>
Classnames use CE_AirportAsphalt_XXXX (i.e CE_AirportAsphalt_Apron). <br>
Asphalt Texture came from [E76_Roads](CE-TA)

### CE_Objects_AirportConcrete (Config within CE_Objects) -- UNDER CONSTRUCTION --

#### Description: 
Contains various Concrete Airport surface assets. <br>
![Link](https://i.gyazo.com/4a0e7efdefaadc71f4fe79c97417da9d.jpg) <br>
Provides the same as CE_Objects_AirportRibbedConcrete but with Smooth Concrete surfaces. <br>
Also provides the same ability to manipulate the Threshold heading texture. <br>
Classnames use CE_AirportConcrete_XXXX (i.e CE_AirportAsphalt_Apron). <br>

### CE_Objects_AirportWhiteGravel (Config within CE_Objects) -- UNDER CONSTRUCTION --

#### Description: 
Contains various White Gravel Airport surface assets. <br>
![Link](https://i.gyazo.com/4a0e7efdefaadc71f4fe79c97417da9d.jpg) <br>
Provides the same as CE_Objects_AirportRibbedConcrete but with White-Gravelled surfaces. <br>
Also provides the same ability to manipulate the Threshold heading texture. <br>
Classnames use CE_AirportWhiteGravel_XXXX (i.e CE_AirportAsphalt_Apron). <br>

### CE_Objects_AirportDarkRibbedConcrete (Config within CE_Objects)

#### Description: 
Contains various Dark Ribbed Concrete Airport surface assets. <br>
![Link](https://i.gyazo.com/ac688655c748c274184b0654ed329df1.jpg) <br>
Provides the same as CE_Objects_AirportRibbedConcrete but with a Darker surface. <br>
Also provides the same ability to manipulate the Threshold heading texture. <br>
Classnames use CE_AirportDarkRibbedConcrete_XXXX (i.e CE_AirportAsphalt_Apron). <br>
Dark Ribbed Concrete Texture came from Arma 3 APEX, it's the Tanoa Runway Texture. <br>
![Link](https://i.gyazo.com/b3c1d3758a069ec7cc1b63941e3c9589.jpg) <br>

### CE_Objects_AirportConcreteBlocks (Config within CE_Objects) -- UNDER CONSTRUCTION --

#### Description: 
Contains various Dark Concrete Blocks Airport surface assets. <br>
![Link](https://i.gyazo.com/4a0e7efdefaadc71f4fe79c97417da9d.jpg) <br>
Provides the same as CE_Objects_AirportRibbedConcrete but with a Concrete Block surface. <br>
Also provides the same ability to manipulate the Threshold heading texture. <br>
Classnames use CE_AirportDarkConcreteBlocks_XXXX (i.e CE_AirportAsphalt_Apron). <br>
Dark Ribbed Concrete Texture came from Arma 3 APEX, it's the Tanoan Elevated Runway Texture. <br>
![Link](https://i.gyazo.com/25e25be31bb5ccaea8fd7269a9ab66e4.jpg) <br>








