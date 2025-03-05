## CE - Terrains (Core) Filepaths
#### Description: 
Contains all the relevant file paths (Roads, Surfaces etc). <br>
The files included here are for reference **ONLY** <br>
To use these files you MUST use **CE - Terrains Core** as a required addon. <br>


### CE_RoadSurfaces (UK)
#### A-Road 
https://www.gov.uk/government/publications/guidance-on-road-classification-and-the-primary-route-network/guidance-on-road-classification-and-the-primary-route-network <br>
Major roads intended to provide large-scale transport links within or between areas. <br>
```
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_a_road.rvmat
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_a_road_ca.paa
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_a_road_end_ca.paa
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_a_road_nohq.paa
```
#### B-Road 
https://www.gov.uk/government/publications/guidance-on-road-classification-and-the-primary-route-network/guidance-on-road-classification-and-the-primary-route-network <br>
Roads intended to connect different areas, and to feed traffic between A-Roads and smaller roads on the network. <br>
```
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_b_road.rvmat
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_b_road_ca.paa
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_b_road_end_ca.paa
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_b_road_nohq.paa
```
#### Unadopted Road
https://www.sabre-roads.org.uk/wiki/index.php?title=Single_track_road <br>
Road which is only wide enough for a single lane of traffic to pass at a time. <br>
```
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_unadopted_road.rvmat
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_unadopted_road_ca.paa
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_unadopted_road_end_ca.paa
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_unadopted_road_nohq.paa
```
#### Unadopted Track
https://www.sabre-roads.org.uk/wiki/index.php?title=Unadopted_road <br>
An unadopted road is any road that does not receive public funding for its maintenance and upkeep <br>
```
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_unadopted_singletrack_road.rvmat
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_unadopted_singletrack_road_ca.paa
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_unadopted_singletrack_road_end_ca.paa
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_unadopted_singletrack_road_nohq.paa
```

#### Single Carriageway
https://www.sabre-roads.org.uk/wiki/index.php?title=Single_carriageway (S2)  <br>
S2 is a typical road, normally provides both directions of travel with their own dedicated lane, normally overtaking is permitted. <br>
```
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_singlecarriageway.rvmat
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_singlecarriageway_ca.paa
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_singlecarriageway_end_ca.paa
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_singlecarriageway_nohq.paa
```
#### Single Carriageway (Highway)
https://www.sabre-roads.org.uk/wiki/index.php?title=Single_carriageway (S2 but with No Overtaking (Solid/Double White Line))  <br>
S2 is a typical road, normally provides both directions of travel with their own dedicated lane, overtaking is forbidden. 
```
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_singlecarriageway_highway.rvmat
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_singlecarriageway_highway_ca.paa
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_singlecarriageway_highway_end_ca.paa
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_singlecarriageway_highway_nohq.paa
\CE_RoadSurfaces\Data\Roadtex_UK\ce_uk_singlecarriageway_highway_smdi.paa
```

### CE_Objects_FiringRanges
```
\CE_Objects\Data\FiringRanges\100_900\900m.paa
\CE_Objects\Data\FiringRanges\100_900\100m.paa
\CE_Objects\Data\FiringRanges\100_900\200m.paa
\CE_Objects\Data\FiringRanges\100_900\300m.paa
\CE_Objects\Data\FiringRanges\100_900\400m.paa
\CE_Objects\Data\FiringRanges\100_900\500m.paa
\CE_Objects\Data\FiringRanges\100_900\600m.paa
\CE_Objects\Data\FiringRanges\100_900\700m.paa
\CE_Objects\Data\FiringRanges\100_900\800m.paa
```

### CE_Objects_AirportXXXX (XXXX being the type of surface, as defined by folder/config, see CE-TC for available surface types)
#### Apron
```
\CE_Objects\Data\AirportXXXX\Apron\Data\apron_box_ca.paa
\CE_Objects\Data\AirportXXXX\Apron\Data\apron_nohq.paa
\CE_Objects\Data\AirportXXXX\Apron\Data\apron_box_nohq.paa
\CE_Objects\Data\AirportXXXX\Apron\Data\apron_ca.paa
```
#### Runway
```
\CE_Objects\Data\AirportXXXX\Runway\Data\runway_skidmarks_touchdown_ca.paa
\CE_Objects\Data\AirportXXXX\Runway\Data\runway_ca.paa
\CE_Objects\Data\AirportXXXX\Runway\Data\runway_end_heading_blank_ca.paa
\CE_Objects\Data\AirportXXXX\Runway\Data\runway_end_threshold_ca.paa
\CE_Objects\Data\AirportXXXX\Runway\Data\runway_skidmarks_aiming_ca.paa
\CE_Objects\Data\AirportXXXX\Runway\Data\runway_skidmarks_middle_ca.paa
```
#### Taxiway
```
\CE_Objects\Data\AirportXXXX\Taxiway\Data\taxiway_turn_ca.paa
\CE_Objects\Data\AirportXXXX\Taxiway\Data\taxiway_hold_position_ca.paa
\CE_Objects\Data\AirportXXXX\Taxiway\Data\taxiway_ILS_hold_position_ca.paa
\CE_Objects\Data\AirportXXXX\Taxiway\Data\taxiway_line_ca.paa
\CE_Objects\Data\AirportXXXX\Taxiway\Data\taxiway_line_horizontal_ca.paa
\CE_Objects\Data\AirportXXXX\Taxiway\Data\taxiway_tcross_ca.paa
\CE_Objects\Data\AirportXXXX\Taxiway\Data\taxiway_tcross_nohq.paa
```

#### RVMATs
```
\CE_Objects\Data\AirportXXXX\RVMATs\taxiway_tcross.rvmat
\CE_Objects\Data\AirportXXXX\RVMATs\apron.rvmat
\CE_Objects\Data\AirportXXXX\RVMATs\apron_box.rvmat
\CE_Objects\Data\AirportXXXX\RVMATs\numbers.rvmat
\CE_Objects\Data\AirportXXXX\RVMATs\numbers_nohq.paa
\CE_Objects\Data\AirportXXXX\RVMATs\runway.rvmat
\CE_Objects\Data\AirportXXXX\RVMATs\runway_nohq.paa
```