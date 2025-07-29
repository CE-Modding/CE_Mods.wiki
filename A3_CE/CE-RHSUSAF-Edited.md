## CE - RHS Edited

### CE_RHSUSAF_AH6M

#### Description: 
Aims to upgrade or improve the MH/AH-6M 'Littlebird'

#### Assets Provided:
- MH-6M
  - Upgraded performance and maneuverability.
  - Useage of CE_Flares (Uses the 480rnd flare "Magazine" + Has 10x "reloads").
  - Upgraded Sensors including Datalinking.

- AH-6M (Includes points above)
  - Increased fuel capacity.
  - Added more pylon presets (See Bottom of this file).

#### Addons Required:
```
"rhsusf_main",
"rhsusf_c_airweapons",
"rhsusf_c_heavyweapons",
"rhsusf_c_melb",
"CE_Air_Munitions",
"CE_Flares",
"CE_MAIN"
```

### Addons Not Required, but loading them alongside this mod will improve things inside this mod:
```
"CE_RHSUSAF_HMDs"
```

### AH-6M Pylon Presets
These presets are available on all AH-6M aircraft, but can create no magazine bugs when swapping between loadouts (idk why, I cant seem to fix this). <br>
Each preset is available as a seperate aircraft with the preset as its default loadout. <br>
```
class Standard // CE_MELB_AH6M_Standard
{
  attachment[]=
  {
    "rhs_mag_ATAS_2",
    "rhs_mag_m134_pylon_3000",
    "rhs_mag_m134_pylon_3000",
    "rhs_mag_M229_19"
  };
  displayname="Standard (M134{APT}+RKT+ATAS)";
};
```
```
class Standard_SLAPT // CE_MELB_AH6M_Standard_SLAPT
{
  attachment[]=
  {
    "rhs_mag_ATAS_2",
    "rhs_mag_m134_pylon_3000_SLAPT",
    "rhs_mag_m134_pylon_3000_SLAPT",
    "rhs_mag_M229_19"
  };
  displayname="Standard (M134{SLAPT}+RKT+ATAS)";
};
```
```
class CE_CAS // CE_MELB_AH6M_CAS
{
  attachment[]=
  {
    "rhs_mag_ATAS_2",
    "rhs_mag_M229_19",
    "rhs_mag_M229_19",
    "rhsusf_mag_gau19_melb_right"
  };
  displayname="CAS (GAU+RKT+ATAS)";
};
```
```
class CE_CAS_HEI // CE_MELB_AH6M_CAS_HEI
{
  attachment[]=
  {
    "rhs_mag_ATAS_2",
    "rhs_mag_M229_19",
    "rhs_mag_M229_19",
    "rhsusf_mag_gau19_melb_right_HEI"
  };
  displayname="Heavy CAS (GAU{HEI}+RKT+ATAS)";
};
```

### CE_RHSUSAF_Ammo

### Description: 
Adds non-existent ammo box types. <br>
Adds UI for quickly seeing what ammo is which in inventory. <br>
Adds ACE specific ammo to ammo boxes.

### Ammo Provided:
- CE_762x51_AP
  - Slightly reduced hit damage amount (AP was far too powerful before this, in my opinion).
    
- CE_762x51_HEI
  - Adds an HEI ammo type, similar to mk211 but with less hit damage amount and less indirect hit damage amount.

### Magazines Provided:
#### ARMOUR PIERCING (AP)
- rhsusf_50Rnd_762x51_m61_ap
  - Includes Inventory/UI image
  - Overwritten to use "CE_762x51_AP" ammo
  - 50rnds
    
- rhsusf_100Rnd_762x51_m61_ap
  - Includes Inventory/UI image
  - Overwritten to use "CE_762x51_AP" ammo
  - 100rnds
 
- CE_200Rnd_762x51_AP
  - Includes Inventory/UI image
  - Uses "CE_762x51_AP" ammo
  - 200rnds

#### ARMOUR PIERCING TRACER (APT)
- CE_100Rnd_762x51_APT
  - Includes Inventory/UI image
  - Uses "CE_762x51_AP" ammo with tracers every 10 (Every 10 rnds a tracer is fired)
  - 100rnds

- CE_200Rnd_762x51_APT
  - Includes Inventory/UI image
  - Uses "CE_762x51_AP" ammo with tracers every 10 (Every 10 rnds a tracer is fired)
  - 200rnds
  
#### HIGH EXPLOSIVE INCENDIARY (HEI)
- CE_100Rnd_762x51_HEI
  - Includes Inventory/UI image
  - Uses "CE_762x51_HEI" ammo with tracers every 10 (Every 10 rnds a tracer is fired)
  - 100rnds
    
- CE_200Rnd_762x51_HEI
  - Includes Inventory/UI image
  - Uses "CE_762x51_HEI" ammo with tracers every 10 (Every 10 rnds a tracer is fired)  - 200rnds

#### INFRARED DIM-BURNING TRACER (IRDIM)
- CE_100Rnd_762x51_IRDIM
  - Includes Inventory/UI image
  - Uses "ACE_B_762x51_Tracer_Dim" ammo
  - 100rnds
  - 
- CE_200Rnd_762x51_IRDIM
  - Includes Inventory/UI image
  - Uses "ACE_B_762x51_Tracer_Dim" ammo
  - 200rnds
 
- CE_100Rnd_556x45_IRDIM
  - Includes Inventory/UI image
  - Uses "ACE_B_556x45_Ball_Tracer_Dim" ammo
  - 100rnds
 
- CE_200Rnd_556x45_IRDIM
  - Includes Inventory/UI image
  - Uses "ACE_B_556x45_Ball_Tracer_Dim" ammo
  - 200rnds

### Addons Required:
```
"rhsusf_main",
"ace_ballistics",
"CE_RHSUSAF_MagsAmmo_Data", <---- Literally just contains UI elements. 
"CE_MAIN"
```

### Adding Inventory UI to your mods
within the CfgMagazines for your mod, you need to define the chosen paa, using "picture=". 
Such like this:
```
picture="\CE_RHSUSAF_MagsAmmo_Data\ui\magazine_AP.paa";
```
**I have included 2 templates for you to download and use (Providing you follow my Licence!)**

#### Template (Without Ammo Type UI)
- picture="\CE_RHSUSAF_MagsAmmo_Data\ui\Zmagazine_Template.paa";
- [Download Here](https://drive.google.com/file/d/1Bwrg2zBd4fce8uJwWleIlmHqVYH_dLkU/view?usp=sharing) <br>
![Template Magazine UI Picture (Without Ammo Type UI)](https://i.gyazo.com/87cb37003d08225567dc0cbd8d892a52.png)

#### Template (With Ammo Type UI)
- picture="\CE_RHSUSAF_MagsAmmo_Data\ui\magazine.paa";
- [Download Here](https://drive.google.com/file/d/1BmybmhwpsNwYL7QSV8t5zpWSEZVp0gX9/view?usp=sharing) <br>
![Template Magazine UI Picture (With Ammo Type UI)](https://i.gyazo.com/f8ccb6db93764941b184df2386926ff6.png)

#### ARMOUR PIERCING (AP)
- picture="\CE_RHSUSAF_MagsAmmo_Data\ui\magazine_AP.paa"; <br>
![AP Magazine UI Picture](https://i.gyazo.com/6687607f3898c45ee9f75211d1caf74e.png)

#### ARMOUR PIERCING TRACER (AP-T)
- picture="\CE_RHSUSAF_MagsAmmo_Data\ui\magazine_AP-T.paa"; <br>
![AP-T Magazine UI Picture](https://i.gyazo.com/73d8cec73b10fef7d40a5752e4e3d35e.png)

#### HIGH EXPLOSIVE INCENDIARY (HEI)
- picture="\CE_RHSUSAF_MagsAmmo_Data\ui\magazine_HEI.paa"; <br>
![HEI Magazine UI Picture](https://i.gyazo.com/6f62e969ac8f7a7664ba3f8d3627c05d.png)

#### HIGH EXPLOSIVE INCENDIARY (HEI-T)
- picture="\CE_RHSUSAF_MagsAmmo_Data\ui\magazine_HEI-T.paa"; <br>
![HEI Magazine UI Picture](https://i.gyazo.com/273b89108daef38f921d4053cc6c6133.png)

#### HIGH EXPLOSIVE INCENDIARY (HEIAP)
- picture="\CE_RHSUSAF_MagsAmmo_Data\ui\magazine_HEIAP.paa"; <br>
![HEI Magazine UI Picture](https://i.gyazo.com/603bcbec446a5257cff3439bd3587bf0.png)

#### HIGH EXPLOSIVE INCENDIARY (HEIAP-T)
- picture="\CE_RHSUSAF_MagsAmmo_Data\ui\magazine_HEIAP-T.paa"; <br>
![HEI Magazine UI Picture](https://i.gyazo.com/6e47a590ef9cc7488ec0fe06c143e193.png)

#### INFRARED DIM-BURNING TRACER (IRDIM)
- picture="\CE_RHSUSAF_MagsAmmo_Data\ui\magazine_IRDIM.paa"; <br>
![IRDIM Magazine UI Picture](https://i.gyazo.com/18d9bcad9ecdf025f994ffb361d5c535.png)

### RHICC_RHS

#### Description: 
Adds a bridge between RHSUSAF and [RHICC](https://steamcommunity.com/sharedfiles/filedetails/?id=2942075551) <br>

- RHICC mod is setup as softdependency, it only functions if you subscribe and load "RHICC (Rigid Hull Inflatable Commando Craft)" <br>

- This mod DOES NOT override the standard RHICC. This means the default RHICC assets WILL NOT have/use this config. <br>

#### Assets Provided:
- RHS_RHICC_MAIN
  - Baseclass, inherits from RHICC_MAIN
  - Overrides ammo & magazines being used, to be either RHS or Custom ones.
  - Added to SOCOM faction
  - Added SWCC crew.

- RHS_RHICC_GREEN
  - Green texture

- RHS_RHICC_GREY
  - Grey texture

#### Required Addons:
```
"rhsusf_main",
"rhsusf_c_troops",
"rhsusf_c_markvsoc",
"A3_Boat_F",
"A3_Boat_F_Civilian_Boat",
"CE_MAIN",
"CE_RHSUSAF_MagsAmmo",
"RHICC"
```

### CE_RHSUSAF_Equipment_Data

#### Description: 
Provides textures for CE_RHSUSAF_Equipment (See Below) <br>

#### Permissions Obtained:
- Simpel (Helmets, Smocks, Gorkas) <br>
![Simpel's Permission](https://i.gyazo.com/875bc98c526b2af7f9fbe3bf022961f8.png)  <br>

### CE_RHSUSAF_Equipment

#### Description: 
Provides config for Equipment re-texturing. <br>

#### Assets Provided:
- ACH Headgear (With ESS & Headset & Norotos/NVG-Mount Variants)
  - Camos Available: UN, Multicam, Tan, M81, White

- Opscore FAST-MT (With Cover & Headset & NSW & Camera Variants)
  - Camos Available: Multicam (Standard/Arid/Tropical/Black), Ranger Green, AOR1, AOR2, Black

#### Required Addons:
```
"rhsusf_main",
"CE_RHSUSAF_Equipment_Data",
"CE_MAIN"
```

### CE_RHSUSAF_VehicleTextures_Data

#### Description: 
Provides textures for CE_RHSUSAF_VehicleTextures (See Below) <br>

#### Permissions Obtained:
- UH-1H (Nemo) <br>
![Nemo's Permission](https://i.gyazo.com/d3a65ccee5fa5d016353af3422859e14.png) <br>

### Bro_MELB_Skins

#### Description: 
Provides MELB textures for CE_RHSUSAF_VehicleTextures (See Below) <br>

#### Permissions Obtained:
- MELB (Bromine) <br>
![Bromine's Permission](https://i.gyazo.com/c33240301703bb22bec5a02f7ad6840f.png) <br>

### CE_RHSUSAF_VehicleTextures

#### Description: 
Provides config for Vehicle re-texturing. <br>

#### Assets Provided:
- MELB
  - Camos Available: UN, Multicam, Tan, M81, White

- UH-1H
  - 