# Pre-Processing the ATCO-CIF Timetable

The first step in data preparation is to pre-process the ATCO-CIF timetable files. Not only does the ATCO-CIF file contain details of every route and arrival time, the file also contains the geographic location of each bus stop. Examination of the data revealed that for a select few stops the lookup data was missing leading to the ATCO-CIF to GTFS file conversion failing. Once pre-processing is complete, it is then possible to perform the conversion to GTFS. The script for processing the ATCO-CIF files can be found in `/timetable_processing/`. The script, written in R, is called [atco_cif_preprocessing.R](https://github.com/ESRC-CDRC/ihm_accessibility/blob/master/timetable_processing/atco_cif_preprocessing.R). 

To run the script:
1. A directory should be created which contains the original ATCO-CIF file. The format used here is year_month.
2. The `atco_cif_preprocessing.R` script should be opened in R and the required libraries installed and imported.
3. Alter the `Working Directory` to the previously created directory containing the CIF file.
4. Select and run the remainder of the script. A new file, `ATCO_430_BUS_Processed.CIF` will be created in the working directory.

# Conversion of processed ATCO-CIF to GTFS format

Having prepared the ATCO-CIF file, it should now be possible to convert the data to GTFS format. GTFS [General Transit Feed Specification](https://developers.google.com/transit/gtfs/) is a industry standard format for the sharing of transit data. The conversion is performed using the onebusway-uk-atco-cif-to-gtfs.jar program. The Github repository can be found [here](onebusaway-uk-atco-cif-to-gtfs-converter.jar). To run the script, the following steps must be taken.

1. Navigate to the directory containing the processed CIF file created in Part 1.
2. Run the following line in terminal to run the converter file. (This can also be run using the Anaconda Prompt Terminal if using Windows)

`java -jar onebusaway-uk-atco-cif-to-gtfs-converter.jar --vehicleType="bus" ATCO_430_BUS_Processed.CIF gtfs_output_path.gtfs`

It is quite possible that an error will be thrown when the script is run. The error message is not overly clear, however, might include reference to a specific line in the CIF file or information about a missing stop ID. In the case of a missing Stop ID, this means that the supplementary information about the stop is not present at the end of the CIF file. It may be necessary to use alternative data sources to identify the stop position. Note, the stop position is recorded in OS Easting and Northing.




