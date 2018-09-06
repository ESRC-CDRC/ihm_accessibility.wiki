# Introduction

The objective of this script is to create a graph file on the server, load the additional required files and then create transit time tables. The script is based on performing the analysis on a redhat server but should be easily transferable. 

Before beginning you will require:
* [Open Trip Planner 1.2.0 Direct Download](https://repo1.maven.org/maven2/org/opentripplanner/otp/1.2.0/otp-1.2.0.jar)
* [Jython Standalone 2.7.0 Direct Download](http://search.maven.org/remotecontent?filepath=org/python/jython-standalone/2.7.0/jython-standalone-2.7.0.jar)

# Graph Construction

For the following to work, it is necessary that the Java 8 JDK is installed and available.

1. Within the open trip planner directory create a new file based on year and timetable period. For example, 2016_jul. You should set this as the working directory.
2. Within the directory create a new file called graphs and within this create a file called gb. This file will be used to store the Open Trip Planner graph on completion.

`mkdir -p graphs/gb`

3. From the home directory, copy the ITN data, otp-1.2.0-shaded.jar and python-standalone-2.7.0.jar file.
4. Upload the GTFS files in a zipped folder. (I called the compressed file test.gtfs.zip which worked.)

Having completed the above, the directory should contain five files files. It is now possible to create the graph file. 

5. In terminal, navigate to the directory. The following command will search for the GTFS and ITN street network.

`java -Xmx2G -d64 -server -jar ../otp-1.2.0-shaded.jar --basePath . --build .`

The graph building process should take in the region of 3 minutes. In this case, the file was around 600Mb.

6. Move the Graph.obj file the has been created into the gb directory within the graphs directory.

`mv Graph.obj graphs/gb/Graph.obj`

7. Once the graph has been constructed, the .osm ITN file is no longer required. This can be removed to avoid duplication of files. 

# Routing Preparation

## Routing Data Preparation

1. In the home directory create an empty directory called results. This will be used to store the outputted transit data.
2. Upload the split origin and destination data for the appropriate year. The most efficient approach to achieve this is to split the file and then uplaod the data in a zipped format. This can be unzipped using terminal.

`unzip split_od_data.zip`

3. Once unzipped, the file should be renamed as OD_lists.

`mv split_od_data OD_lists`

Note: Zipped copies of the OD_lists are available on the IHM server in Data > OTP_origin_destination_data folder.

## Routing Script Preparation

1. A pro forma script is provided for the routing in the Accessibility Analysis directory. Based on the year being analysed, the following parameters should be changed. 

* The year should be updated to reflect the year for which the data being analysed. In the pro forma script the year is set as 2013.
* The date which the calculation is being performed for should be updated. Note, each timetable has a very limited window of validity. Details of the dates covered can be found in the calendar file within the GTFS file. 
* The file should be saved to reflect the date for which the analysis will be performed. 
* The python script should be saved in the top directory for the timetable period (<year_month>)

## Routing Script Execution

With the data prepared and python script refactored, it should then be possible to execute the script. From the Timetable period directory, execute the following script.

`java -cp ../otp-1.2.0-shaded.jar:../jython-standalone-2.7.0.jar org.opentripplanner.standalone.OTPMain --script IHM_qy_accessibility_split_loop_2015_oct.py`

The output of this script will be written to the home directory into the results folder. 