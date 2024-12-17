## CE - Australian Defence Force

### CE_AUS_Navy

#### Description: 
Is the parent mod, inherits from all other pbos to create the final faction config. 

#### Addons Required:
```
"CE_MAIN",
"CE_Naval_Ships",
"CE_AUS_Navy_FactionBase"
```

### CE_AUS_Navy_FactionBase

#### Description:
Provides groundwork for the Faction, including Weapons, Gear, Names etc.

#### Assets Provided:
- Foldername "Crew"
  - Adds all ship related equipment (Anti-Flash, Cap, Vest).

- Foldername "DPNU"
  - Adds all the DPNU texture files.

- Foldername "GenericNames"
  - Adds the top 100 names for males in Australia.
  - Adds some surnames (Around 30) for males in Australia.

- Foldername "Weapons"
  - Adds pre-configured weapons for use by AI only.

- Foldername "Data"
  - Provides Faction UI data (Flag and Marker).

- The config itself
  - Contains all CE_AUS_Navy base classes, copying 3CB Factions inheritance, adding their randomization attributes. 


### CE_AUS_Navy_VehicleBase

#### Description: 
Provides groundwork for vehicles used by the Faction.

#### Assets Provided:
- N/A