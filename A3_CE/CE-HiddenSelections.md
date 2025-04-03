## CE - Hidden Selections
#### Description: 
Contains all the relevant file paths and/or hiddenselections model.cfg available. <br>


### CE_Air_Munitions
#### CE_AirLaunched_Cruise_Missile_Display
Placeable 'display' model of the ALCM. <br>
```
hiddenSelections[]=
{
    "Body",
    "SeekerCone"
};
hiddenSelectionsTextures[]=
{
    "CE_Air_Munitions\Data\StormShadow\Tex\BodyDisplay_co.paa",
    "CE_Air_Munitions\Data\StormShadow\Tex\BodyDisplay_co.paa"
};
```

### CE_Objects_zAirportCustom_Runway_End_Threshold_Blank
Note that this info is just to show that the Threshold has 2 different selections, the rest of zAirportCustom uses only 1 selection "usertexture" <br>
```
hiddenSelections[]=
{
    "usertexture_heading",
    "usertexture_threshold"
};
```
#### Example:
```
hiddenSelectionsTextures[]=
{
    "ce_grmsa_objects\data\airportasphalt\runway\data\runway_end_heading_test_ca.paa",
    "ce_grmsa_objects\data\airportasphalt\runway\data\runway_end_threshold_ca.paa" 
};
```
![Link](https://i.gyazo.com/56dd2ac789b469e3fe5e43839013229e.jpg) <br>

