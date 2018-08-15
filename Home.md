Welcome to the IHM Accessibility Analysis wiki! This document provides details of the steps required to calculate bus based accessibility using bus timetables, recorded in the ATCO-CIF format, and Ordnance Survey ITN transport network data. The analysis makes use of OpenTripPlanner (see [http://www.opentripplanner.org/](http://www.opentripplanner.org/)), an open-source routing engine.

The datasets involved are:

* Bus Timetables (ATCO-CIF format)
* Ordnance Survey ITN data
* Naptan Stops

Here we provide details of the data processing along with reference to the specific files, tool and data employed.

The data linkage can be considered in three parts.
1. [Conversion of ATCO-CIF to GTFS format](https://github.com/ESRC-CDRC/ihm_accessibility/wiki/ATCO-CIF-to-GTFS)
2. [Conversion of Ordnance Survel GML to .osm format](https://github.com/ESRC-CDRC/ihm_accessibility/wiki/Creating-OSM-files-for-Open-Trip-Planner)
2. [Building and running Open Trip Planner](https://github.com/ESRC-CDRC/ihm_accessibility/wiki/Building-and-Running-Open-Trip-Planner)