## CE - Aviation

### CE_Air_Munitions

#### Description: 
Provides various aviation munitions, that are able to be fitted to most aircraft including helicopters. 

#### Assets Provided:
- (CE) Air-Launched Cruise Missile (ALCM)
  - Has a proper p3d that resembles the [Storm Shadow](https://www.mbda-systems.com/products/deep-strike/storm-shadow-scalp)
  - Functions as a proper ALCM should. 
  - Has a display 'vehicle' that includes hidden selections (See [Filepaths](CE-Filepaths) for more info)

- (CE) AGM-114L HARM
  - Is a Radar Guided AGM-114L for use in SEAD operations.
  - Built for realism purposes, as technically in Arma 3 any Anti-Vehicle missile can be used against Radars; though this AGM has better range and firepower, ideal for pop-up attacks.
  - Pylon carries 2 Missiles. 
 
- (CE) AGM-89E HARM
  -  Is a Radar Guided Missile for use in SEAD operations.
  -  Built for realism purposes, as technically in Arma 3 any Anti-Vehicle missile can be used against Radars; though this missile has better range and firepower, ideal for Wild Weasel attacks.
 
- (CE) Fuel Tank
  - Is just a dummy weapon, made to look cool!
  - If you do manage to launch it/explode it, it has **5000** hit and **1100** explosion damage!
 
- (CE) 50cal Gunpod
  - Is literally just a .50cal, in a gunpod.
  - Has 1000 rounds with red tracers.

- (RHS) GAU19 (MELB) [SLAP/T]
  - Overwrites the displayname to reflect ammo change (MELB) "GAU-19/A (SLAP/T)".
  - Uses *custom* SLAP/T ammo
  - ONLY useable on the RHS AH-6

- (CE) GAU19 (MELB) [HEIAP/T]
  - Inherits from above.
  - Changes displayname to reflect ammo change "GAU-19/A (HEIAP/T)".
  - Uses *custom* HEIAP/T ammo.
  - ONLY useable on the RHS AH-6

- (CE) GAU19 Gunpod [SLAP/T]
  - Same concept as 50cal Gunpod, but with a GAU19.
  - Uses *custom* SLAP/T ammo.

- (CE) GAU19 Gunpod [HEIAP/T]
  - Same concept as 50cal Gunpod, but with a GAU19.
  - Uses *custom* HEIAP/T ammo.
 
- (RHS) M134 (MELB) [AP/T]
  - Overwrites the displayname for the RHS M134 (MELB) "M134 (AP/T)".
  - Uses default RHS AP/T ammo.
  - ONLY useable on the RHS AH-6

- (CE) M134 (MELB) [SLAP/T]
  - Overwrites the displayname for the RHS M134 (MELB) "M134 (SLAP/T)".
  - Uses *custom* SLAP/T ammo.
  - ONLY useable on the RHS AH-6

- (CE) M134 Gunpod [AP/T]
  - Same concept as 50cal Gunpod, but with a M134.
  - Uses default RHS AP/T ammo.

- (CE) M134 Gunpod [SLAP/T]
  - Same concept as 50cal Gunpod, but with a M134.
  - Uses *custom* SLAP/T ammo.

#### Addons Required:
```
"rhsusf_main",
"rhsusf_c_airweapons",
"rhsusf_c_heavyweapons",
"CE_MAIN"
```

##### P3Ds Information
P3Ds included in this pbo, within the DynamicLoadout folder are sourced from [Aegis's open source repository](https://github.com/senicluxus/A3_Aegis_Public_Releases/tree/main).


### CE_Air_Equipment
Provides various some aviation related equipment. <br>

The JMHCS is entirely a softdependency mod, that only functions if you subscribe and load "FIR AWS"

#### Assets Provided:
- HGU-56P
  - Overwrites the olive HGU-56p.
  - Overwrites the texture to be fully olive texture, rather than semi-olive/semi-black.
  - Includes overwrite for Visor & Mask models. 

  ![HGU-56P in Action](https://i.gyazo.com/29a72a5d162e2979d62f36e8a3a171bf.jpg)

- JHMCS Type 2 Green
  - Adds new FIR AWS JHMCS helmet, in olive green.
  - Copies config from the default FIR AWS JHMCS helmet.
  - Includes Visor & Mask switching config. 

  ![JHMCS Type 2 Green in Action](https://i.gyazo.com/d4676fbcee08600479293d66f13f029e.jpg)

#### Addons Required:
```
"rhsusf_main",
"rhsusf_c_troops"
"CE_MAIN"
```

#### SoftDependency Addons:
```
"FIR_PilotCrewPack_US"
```

### CE_Flares
This is an edit of vanilla aviation flares. <br>
**This will not work on any vehicle that doesn't have the "CE_CMLauncher" that this mod creates aka it will only work on vehicles that require this mod. ** <br>
This also combines IR and Chaff into one single flare, which does in fact matter (even more so when using RHS with its IR tracking munitions). <br>

#### Assets Provided:
- 240rnd Flare/Chaff 'Magazine'
- 480rnd Flare/Chaff 'Magazine'
- 52rnd Flare/Chaff 'Magazine'
- 160rnd Flare/Chaff 'Magazine'

#### Includes Several 'Modes of Fire'
- Single
  - Drops 1 round from EACH dispenser.

- Burst (3)
  - Drops 3 rounds from EACH dispenser.

- Burst (8)
  - Drops 8 rounds from EACH dispenser.

- DISP
  - Drops 20 rounds from EACH dispenser.
  - Meant to used for Display purposes, can be used to confuse multiple close missiles.
  - Is my personal favourite (See me using this mode in desperation [here](https://youtu.be/er34j0fCRyo?si=-SbWvYDt-Sq2qFHG&t=61)).

- AIBurst
  - FOR AI USE ONLY -- PLAYERS CANNOT ACCESS
  - Drops 10 rounds from EACH dispenser.


#### Addons Required:
```
"CE_MAIN"
```

#### Adding Support to Non - CalEagle Modding assets
I highly suggest you add support in this order:
  - You need to add "CE_Flares" to the required addons of your mod.
  - You need to properly inherit the desired aircraft that you wish to change.
  - Under the 'Weapons[]={};' section, you need to add "CE_CMLauncher".
  - Under the 'Magazines[]={};' section, you need to add the desired Flare Magazine, as well as how many spare magazines you want.
    - For the RHS USAF AH-6M Mod, I have 10 Magazines.
  - Double check that further iteration of your aircraft do not inherit/override the 'Weapons[]={};' or 'Magazines[]={};' sections.

**'Weapons[]={};' section example, using the RHS USAF AH-6M:**
```
weapons[]=
{
  "rhs_weap_laserDesignator_AI",
  "CE_CMLauncher"
};
```

**'Magazines[]={};'' section example, using the RHS USAF AH-6M:**
```
magazines[]=
{
  "rhs_laserfcsmag",
  "CE_480rnd_CMFlare_Chaff_Magazine",
  "CE_480rnd_CMFlare_Chaff_Magazine",
  "CE_480rnd_CMFlare_Chaff_Magazine",
  "CE_480rnd_CMFlare_Chaff_Magazine",
  "CE_480rnd_CMFlare_Chaff_Magazine",
  "CE_480rnd_CMFlare_Chaff_Magazine",
  "CE_480rnd_CMFlare_Chaff_Magazine",
  "CE_480rnd_CMFlare_Chaff_Magazine",
  "CE_480rnd_CMFlare_Chaff_Magazine",
  "CE_480rnd_CMFlare_Chaff_Magazine"
};
```

### CE_HangarGates
This is a minor mod that just adds in premade compostions for "SilentFox's ★ Aircraft Shelter Gate" <br>

- It is entirely a softdependency mod, that only functions if you subscribe and load "SilentFox's ★ Aircraft Shelter Gate". <br>
- It also contains a CUP softdependency, that only functions if you subscribe and load "CUP Terrains - Core". <br>

![Hangar Gates in Action](https://i.gyazo.com/4bf17449fd4fc1e11814d7f271e5bb38.jpg)

#### Assets Provided:
- Green Hangar with Upwards Rolling Gate
  - Adds compositon that uses Vanilla Green Hangar, adding in the appropriate upward rolling Aircraft Shelter Gate.

- Tan Hangar with Upwards Rolling Gate
  - Adds compositon that uses CUP's Tan Hangar, adding in the appropriate upward rolling Aircraft Shelter Gate.

#### Required Addons:
```
"SilentF0x_Airplanehangar_Gate"
```
#### SoftDependency Addons:
```
"CUP_Core"
```