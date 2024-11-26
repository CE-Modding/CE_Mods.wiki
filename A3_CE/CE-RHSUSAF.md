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
```
class Standard
{
  attachment[]=
  {
    "rhs_mag_M151_7",
    "rhs_mag_m134_pylon_3000",
    "rhs_mag_m134_pylon_3000",
    "rhs_mag_M151_7"
  };
  displayname="Standard (M134{APT}+RKT)";
};
```
```
class Standard_SLAP
{
  attachment[]=
  {
    "rhs_mag_M151_7",
    "rhs_mag_m134_pylon_3000_SLAP",
    "rhs_mag_m134_pylon_3000_SLAP",
    "rhs_mag_M151_7"
  };
  displayname="Standard (M134{SLAP}+RKT)";
};
```
```
class CE_CAS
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
class CE_CAS_SLAP
{
  attachment[]=
  {
    "rhs_mag_M229_19",
    "rhs_mag_m134_pylon_3000_SLAPT",
    "rhs_mag_m134_pylon_3000_SLAPT",
    "rhsusf_mag_gau19_melb_right"
  };
  displayname="CAS (GAU+M134{SLAPT}+RKT)";
};
```
```
class CE_CAS_HEI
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
```
class CE_CAS_SLAP_HEI
{
  attachment[]=
  {
    "rhs_mag_M229_19",
    "rhs_mag_m134_pylon_3000_SLAPT",
    "rhs_mag_m134_pylon_3000_SLAPT",
    "rhsusf_mag_gau19_melb_right_HEI"
  };
  displayname="Heavy CAS (GAU{HEI}+M134{SLAPT}+RKT)";
};
```

### CE_RHSUSAF_Ammo

### Description: 
Adds non-existent ammo box types. <br>
Adds UI for quickly seeing what ammo is which in inventory.  <br>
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
#### ARMOUR PIERCING (AP)
- picture="\CE_RHSUSAF_MagsAmmo_Data\ui\magazine_AP.paa";
  ![AP Magazine UI Picture](https://gyazo.com/6687607f3898c45ee9f75211d1caf74e)

#### ARMOUR PIERCING TRACER (APT)
#### HIGH EXPLOSIVE INCENDIARY (HEI)
#### INFRARED DIM-BURNING TRACER (IRDIM)
- picture="\CE_RHSUSAF_MagsAmmo_Data\ui\magazine_AP-T.paa";
- picture="\CE_RHSUSAF_MagsAmmo_Data\ui\magazine_HEI-T.paa";
- picture="\CE_RHSUSAF_MagsAmmo_Data\ui\magazine_IRDIM.paa";
- 