# Instruction for creating .osm files for open trip planner


## Introduction
The objective of these instructions is to explain the process for converting OS ITN files downloaded from Edina Digimap into usable networks for use in Open Trip Planner.

## Import ITN gml data into Postgres

Prior to beginning, a postgres database needs to be available with the postgis extension installed. Once complete, the firt stage of importing data can be completed in QGIS.

1. QGIS 2 should be used. QGIS 3 does not support the OS Translator plugin.
2. Install the OS Translator 2 plugin
  1. You will need to update the plugin such that the correct fields are imported. The following file should be edited as follow:
  `C:\Users\Jens\.qgis2\python\plugins\OSTranslatorII\utils.py`

```
def build_args
  	...
          else:
              args.insert(0, '-append')
  	    # add! :
              args.extend(['--config', 'PG_LIST_ALL_TABLES', 'YES'])
```


  2. Based on [https://www.github.com/wrass/ITN-QGIS-pgRouting], it is suggested that the configuration file for the ITN converter file is updated. The file can be found in the QGIS python plugins folder under OS OSTranslatorII and then gfs.
  ```
  <PropertyDefn>
      <Name>environmentqualifier_classification</Name>
      <ElementPath>environmentQualifier|classification</ElementPath>
      <Type>StringList</Type>
    </PropertyDefn>
    <PropertyDefn>
      <Name>environmentqualifier_instruction</Name>
      <ElementPath>environmentQualifier|instruction</ElementPath>
      <Type>StringList</Type>
    </PropertyDefn>
  ```
3. Create a connection to the postgresql database in QGIS.
4. Restart QGIS. Otherwise the conenction will not appear in the OS Translator tool.
5. Set the parameters as follows
  1. Label doesn't matter
  2. Dataset = 'OS Mastermap ITN (v7)'
  3. Connection set to your postgresql database
  4. Schema should be set. here we use format itn_year
  5. select create spatial index, remove duplicates and import boundary.
  6. Set the input directory as the file containing the appropriate ITN gml data.
6. The tool will run and if successful, a new schema will have been created in the database with the appropriates data files.

## Convert the Postgres ITN data to a routing table

In the same  directory, you can open and run the `create_ihm_network_dataset.sql` file. Prior to running this, you should update the date such that it reflects the period being processed. The file reads in the itn_year schema and outputs to the itn_year_out schema.

## Convert the ITN routing data to an osm file.

In the same directory, the python file `ihm_python_ogr2ogr_script.python` can be used to convert the database data to an .osm file. You will need to update the working directory, the directory where the scripts are installed and the output directory. Also ensure that the table names and schemas are correct.

In my case, I ran this on windows using the annaconda cmd prompt however should be easily usable on a linux system.
