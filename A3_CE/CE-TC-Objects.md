## CE_Objects as part of 'CE - Terrains (Core)'
#### Description: 
Contains Personally Created (Or Bought) assets. <br>
This pbo is published under my [APL-ND](https://github.com/Eagle-Studios/CE_Mods/blob/main/LicenseStrict.md) <br>

### CE_Objects_UserTexturePack (Config within CE_Objects)

#### Description: 
Contains blank user texture files.

#### Assets Provided:
- [UserTexturePack](https://steamcommunity.com/sharedfiles/filedetails/?id=2230748647)
 - I have expanded this to include rotated p3ds that function as surface decals.

### CE_Objects_FiringRanges (Config within CE_Objects)

#### Description: 
Contains Models & Textures for Firing Ranges.

#### Assets Provided:
- CE_Objects_FiringRanges_RangeDistanceSigns_XXXm
 - Has 100m/200m/300m/400m/500m/600m/700m/800m/900m boards.
 - Uses the Big Billboard as a base, but only for the config attributes. <br>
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
Classnames use CE_AirportAsphalt_XXXX (i.e CE_AirportAsphalt_Apron). <br>
Asphalt Texture came from [E76_Roads](CE-TA)

### CE_Objects_AirportConcrete (Config within CE_Objects) -- UNDER CONSTRUCTION --

#### Description: 
Contains various Concrete Airport surface assets. <br>
![Link](https://i.gyazo.com/4a0e7efdefaadc71f4fe79c97417da9d.jpg) <br>
Provides the same as CE_Objects_AirportRibbedConcrete but with Smooth Concrete surfaces. <br>
Classnames use CE_AirportConcrete_XXXX (i.e CE_AirportAsphalt_Apron). <br>

### CE_Objects_AirportWhiteGravel (Config within CE_Objects) -- UNDER CONSTRUCTION --

#### Description: 
Contains various White Gravel Airport surface assets. <br>
![Link](https://i.gyazo.com/4a0e7efdefaadc71f4fe79c97417da9d.jpg) <br>
Provides the same as CE_Objects_AirportRibbedConcrete but with White-Gravelled surfaces. <br>
Classnames use CE_AirportWhiteGravel_XXXX (i.e CE_AirportAsphalt_Apron). <br>

### CE_Objects_AirportDarkRibbedConcrete (Config within CE_Objects)

#### Description: 
Contains various Dark Ribbed Concrete Airport surface assets. <br>
![Link](https://i.gyazo.com/ac688655c748c274184b0654ed329df1.jpg) <br>
Provides the same as CE_Objects_AirportRibbedConcrete but with a Darker surface. <br>
Classnames use CE_AirportDarkRibbedConcrete_XXXX (i.e CE_AirportAsphalt_Apron). <br>
Dark Ribbed Concrete Texture came from Arma 3 APEX, it's the Tanoa Runway Texture. <br>
![Link](https://i.gyazo.com/b3c1d3758a069ec7cc1b63941e3c9589.jpg) <br>

### CE_Objects_AirportConcreteBlocks (Config within CE_Objects) -- UNDER CONSTRUCTION --

#### Description: 
Contains various Dark Concrete Blocks Airport surface assets. <br>
![Link](https://i.gyazo.com/4a0e7efdefaadc71f4fe79c97417da9d.jpg) <br>
Provides the same as CE_Objects_AirportRibbedConcrete but with a Concrete Block surface. <br>
Classnames use CE_AirportDarkConcreteBlocks_XXXX (i.e CE_AirportAsphalt_Apron). <br>
Dark Ribbed Concrete Texture came from Arma 3 APEX, it's the Tanoan Elevated Runway Texture. <br>
![Link](https://i.gyazo.com/25e25be31bb5ccaea8fd7269a9ab66e4.jpg) <br>

### CE_Objects_zAirportCustom (Config within CE_Objects)

#### Description: 
Contains various  Airport surface assets that are ready to made into custom assets. <br>
Provides the same textures as CE_Objects_AirportConcrete but hiddenSelections being present. <br>
Classnames use CE_AirportCustom_XXXX (i.e CE_AirportCustom_Apron). <br>
##### IMPORTANT: 
**ONLY use these assets for missions!** <br>
Do not use these for terrains, A3 doesnt like hiddenSelections in WRPs, these decals will be invisible if used in GRM/TB. <br>
If you wish for a new surface type to be added in order for you to use it for Terrain Creation, please submit a [github ticket](https://github.com/Eagle-Studios/CE_Mods/issues) stating this, and include relevant texture files. <br>

### CE_Objects_AirportAssets_Helipads

#### Description: 
Contains Airport Helipad assets.
I have added a simple naming convention "[Helipad Type (I.e Military, Civilian, Rescue)] Colour of Helipad" ex: [Rescue] White with Red H 

#### Assets Provided:

  - CE_Airport_Helipads_A3_Square
    - A3 Square Helipad w/ Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>
  
  - CE_Airport_Helipads_A3_Square_Outline
    - A3 Square Helipad w/o Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

  - CE_Airport_Helipads_A3_Square_OutlineMid
    - A3 Square Helipad w/o Marking (Mid Piece)
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

  - CE_Airport_Helipads_A3_Square_OutlineEnd
    - A3 Square Helipad w/o Marking (End Piece)
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

  - CE_Airport_Helipads_A3_SquareRescue
    - A3 Square Rescue Helipad w/ Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>
  
  - CE_Airport_Helipads_A3_SquareRescue_Outline
    - A3 Square Rescue Helipad w/o Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

  - CE_Airport_Helipads_A3_SquareRescue_OutlineMid
    - A3 Square Rescue Helipad w/o Marking (Mid Piece)
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>
  
  - CE_Airport_Helipads_A3_SquareRescue_OutlineEnd
    - A3 Square Rescue Helipad w/o Marking (End Piece)
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

  - CE_Airport_Helipads_CE_SquareCC
    - C&C Generals Helipad w/ Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>
  
  - CE_Airport_Helipads_CE_SquareCC_Outline
    - C&C Generals Helipad w/o Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>
  
  - CE_Airport_Helipads_CE_SquareCC_OutlineMid
    - C&C Generals Helipad w/o Marking (Mid Piece)
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>
  
  - CE_Airport_Helipads_CE_SquareCC_OutlineEnd
    - C&C Generals Helipad w/o Marking (End Piece)
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

  <br>

  - CE_Airport_Helipads_A3_Circle
    - A3 Circle Helipad w/ Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

  - CE_Airport_Helipads_A3_Circle_Outline
    - A3 Circle Helipad w/o Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

  - CE_Airport_Helipads_A3_CircleJumpTarget
    - A3 Circle Jump Target w/ Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

  - CE_Airport_Helipads_A3_CircleCiv
    - A3 Circle Civilian Helipad w/ Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>
  
  - CE_Airport_Helipads_A3_CircleCiv_Outline
    - A3 Circle Civilian Helipad w/o Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

   <br>

  - CE_Airport_Helipads_CE_Hex
    - CE Hexagon Helipad w/ Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

  - CE_Airport_Helipads_CE_Hex_Outline
    - CE Hexagon Helipad w/o Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>
  
  - CE_Airport_Helipads_CE_Hex_OutlineMid
    - CE Hexagon Helipad w/o Marking (Mid Piece)
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

  - CE_Airport_Helipads_CE_Hex_OutlineEnd
    - CE Hexagon Helipad w/o Marking (End Piece)
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

  - CE_Airport_Helipads_CE_HexRescue
    - CE Hexagon Rescue Helipad w/ Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

  - CE_Airport_Helipads_CE_Hex_W_Outline
    - CE Hexagon Helipad w/o Marking
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>
  
  - CE_Airport_Helipads_CE_Hex_W_OutlineMid
    - CE Hexagon Helipad w/o Marking (Mid Piece)
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>

  - CE_Airport_Helipads_CE_Hex_W_OutlineEnd
    - CE Hexagon Helipad w/o Marking (End Piece)
    ![Link](https://i.gyazo.com/6785dfef8cc0d4567152d6c23f9bcf7c.png) <br>
  

  

