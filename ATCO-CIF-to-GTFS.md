# Part 1: Preprocess ATCO-CIF Files

While the raw ATCO-CIF files appear complete, there are a several issues which will lead to errors when attempting to convert to GTFS format. These issues relate to the inclusion of certain data tags and missing attribute information. A script for processing the ATCO-CIF files can be found in **_IHM/timetable_processing/_**. The script is called **atco_cif_preprocessing.R**. 

To run the script:
1. A directory should be created which contains the original ATCO-CIF file. The format used here is year_month.
2. The **atco_cif_preprocessing.R** script should be opened in R and the required libraries imported.
3. Alter the **Working Directory** to the previously created directory containing the CIF file.
4. Select and run the remainder of the script. A new file, **ATCO_430_BUS_Processed.CIF** will be created in the working directory.

# Part 2: Convert ATCO-CIF Files to GTFS

Having preprocessed the CIF file, it should now be possible to convert the data to GTFS format. The conversion is performed using the onebusway-uk-atco-cif-to-gtfs.jar programe. The Github repo can be found [here](onebusaway-uk-atco-cif-to-gtfs-converter.jar). To run the script, the following steps must be taken.

1. Navigate to the directory containing the processed CIF file created in Part 1.
2. Run the following line in to run the converter file.

`java -jar onebusaway-uk-atco-cif-to-gtfs-converter.jar --vehicleType="bus" ATCO_430_BUS_Processed.CIF gtfs_output_path.gtfs`

* It is quite possible that an error will be thrown when the script is run. The error message is not overly clear, however, might include reference to a specific line in the CIF file or information about a missing stop ID. 
* In the case of a missing Stop ID, this means that the supplementary information about the stop is not present at the end of the CIF file. It may be necessary to use alternative data sources to identify the stop position. Note, the stop position is recorded in OS Eastings and Northings.




