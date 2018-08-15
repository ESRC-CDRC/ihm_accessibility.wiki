Welcome to the IHM Accessibility Analysis wiki! This document provides details of the steps required to calculate bus based accessibility using bus timetables, recorded in the ATCO-CIF format, and Ordnance Survey ITN transport network data. The analysis makes use of OpenTripPlanner (see [http://www.opentripplanner.org/](http://www.opentripplanner.org/)), an open-source routing engine.

The datasets involved are:

* Bus Timetables (ATCO-CIF format)
* Ordnance Survey ITN data
* Naptan Stops

Here we provide details of the data preparation and processing along with reference to the specific files, tool and data employed.

As part of the data preparation process, it is necessary that the Bus timetables and Ordnance Survey data be transformed into a format suitable for use with OpenTripPlanner. It is necessary that the bus timetable be converted from ATCO-CIF format to GTFS format and that the Ordnance Survey Data be converted from gml to the OpenStreetMap format, .osm) 

1. [Conversion of ATCO-CIF to GTFS format](https://github.com/ESRC-CDRC/ihm_accessibility/wiki/ATCO-CIF-to-GTFS)
2. [Conversion of Ordnance Survel GML to .osm format](https://github.com/ESRC-CDRC/ihm_accessibility/wiki/Creating-OSM-files-for-Open-Trip-Planner)

Once the input data have been transformed, it is then possible to perform the accessibility analysis using Open Trip Planner. Here, the goal is to calculate the journey time between Output Area Population Weighted Centroids and a collection of key POIs including GPs, Clinics, Hospitals, Train Stations and Supermarkets. 

1. [Building and running Open Trip Planner](https://github.com/ESRC-CDRC/ihm_accessibility/wiki/Building-and-Running-Open-Trip-Planner)