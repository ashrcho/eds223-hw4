# EDS 223 - Assignment 4 - Identifying the impacts of the 2021 Texas winter storms using geospatial analysis.
![Spatial Image](https://upload.wikimedia.org/wikipedia/commons/1/17/Houston_bmhd_2021047_lrg_Feb_16_2021.jpg?utm_source=en.wikipedia.org&utm_campaign=index&utm_content=original)
This repository contains a spatial analysis project that examines changes in nighttime light intensity before and after power outages caused by a series of extreme winter storms in Houston, Texas, using remotely sensed satellite data.

## Repository Structure
```
eds223-hw4/
├── README.md
├── texas_blackout.qmd
└── .gitignore
  ├── data
    ├── ACS_2019_5YR_TRACT_48_TEXAS.gdb
    ├── VNP46A1
    ├── gis_osm_buildings_a_free_1.gpkg
    └── gis_osm_roads_free_1.gpkg 
```
Note: the data folder was not included in this repository due to its size. 
 
## Data Access

1. **Night lights:** Daily VIIRS night lights imagery (VNP46A1) from NASA's LAADS DAAC, covering tiles h08v05 and h08v06 on 2021-02-07 (before the storm) and 2021-02-16 (during the blackout). These two dates were chosen because they had little cloud cover. Files were pre-downloaded and preprocessed, and are stored in the `VNP46A1` folder.

2. **Roads:** OpenStreetMap road data for Texas, downloaded from Geofabrik and preprocessed to include only roads intersecting the Houston metropolitan area (`gis_osm_roads_free_1.gpkg`). Used to exclude areas near highways, since highway traffic produces a lot of night light and could be mistaken for changes in power.

3. **Houses:** OpenStreetMap building data, downloaded from Geofabrik and preprocessed to include only residential buildings in the Houston metropolitan area (`gis_osm_buildings_a_free_1.gpkg`). Used to identify homes that lost power.
 
## Authors and Contributors
- [Ashwin Chockkalingam](https://github.com/ashrcho)
## References/Acknowledgements
- **Night lights (VIIRS VNP46A1):** Román, M.O., et al. *VNP46A1 – VIIRS/NPP Daily Gridded Day Night Band 15 arc-second Linear Lat Lon Grid Night*, Collection 001. NASA Level-1 and Atmospheric Archive & Distribution System Distributed Active Archive Center (LAADS DAAC). https://doi.org/10.5067/VIIRS/VNP46A1.001. Tiles h08v05 and h08v06 for 2021-02-07 and 2021-02-16, downloaded and prepared by the EDS 223 teaching team.

- **Roads:** OpenStreetMap contributors. *OpenStreetMap roads data for Texas*. Retrieved via Geofabrik GmbH, https://download.geofabrik.de/. Subset to the Houston metropolitan area (`gis_osm_roads_free_1.gpkg`) by the EDS 223 teaching team. Data © OpenStreetMap contributors, available under the Open Database License (ODbL). 

- **Buildings/houses:** OpenStreetMap contributors. *OpenStreetMap buildings data for Texas*. Retrieved via Geofabrik GmbH, https://download.geofabrik.de/. Subset to houses in the Houston metropolitan area (`gis_osm_buildings_a_free_1.gpkg`) by the EDS 223 teaching team. Data © OpenStreetMap contributors, available under the Open Database License (ODbL). 
