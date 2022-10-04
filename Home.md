Welcome to the IHM Accessibility Analysis wiki! This wiki provides details of the steps required to calculate bus based accessibility using bus timetables, recorded in the ATCO-CIF format, and Ordnance Survey ITN transport network data. The analysis makes use of OpenTripPlanner (see [http://www.opentripplanner.org/](http://www.opentripplanner.org/)), an open-source routing engine.

As a first step, download a copy of the repository to your local machine. To do this, select `clone` or `download` and then select `download zip`.

The datasets involved are:

* Bus Timetables (ATCO-CIF format) (details available [here](https://data.gov.uk/dataset/958920c4-f076-4561-92cd-c37514a3bb8b/ulsterbus-and-goldline-timetable-data-1-september-2016).)
* Ordnance Survey ITN data 
* Naptan Stops (details available [here](https://data.gov.uk/dataset/ff93ffc1-6656-47d8-9155-85ea0b8f2251/national-public-transport-access-nodes-naptan).)

As part of the data preparation process, it is necessary that the Bus timetables and Ordnance Survey data be transformed into a format suitable for use with OpenTripPlanner. It is necessary that the bus timetable be converted from ATCO-CIF format to GTFS format and that the Ordnance Survey Data be converted from gml to the OpenStreetMap format, .osm) 

1. [Conversion of ATCO-CIF to GTFS format](https://github.com/ESRC-CDRC/ihm_accessibility/wiki/1.-ATCO-CIF-to-GTFS-Conversion)
2. [Conversion of Ordnance Survey .gml to .osm format](https://github.com/ESRC-CDRC/ihm_accessibility/wiki/2.-Conversion-of-Ordnance-Survey-ITN)

Once the input data have been transformed, it is then possible to perform the accessibility analysis using Open Trip Planner. Here, the goal is to calculate the journey time between Output Area Population Weighted Centroids and a collection of key POIs including GPs, Clinics, Hospitals, Train Stations and Supermarkets. 

3. [Building and running Open Trip Planner](https://github.com/ESRC-CDRC/ihm_accessibility/wiki/3.-Building-and-Running-Open-Trip-Planner)