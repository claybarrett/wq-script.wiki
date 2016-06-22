# About Preprocessing

This script began as a separate tool to compare the dates from WQ data with scenes from Landsat images. The resultant list of images which match an user-defined window of time before and after the WQ sample event is used to select which LS images to download for processing. This list was then incorporated into the next scripts, making a list like it produces non-optional.

# Required Data:
* WQ Data - must include unique identification information about each lake (used to find these records through the rest of the scripts)
* WQ Sample Point Coordinates - OWRB has a list of sample site coordinates, identified by aggregating LAKEID and SITEID
* LS Scene Metadata - list of information about Landsat scenes, which can be fairly quickly acquired by using [EarthExplorer](http://earthexplorer.usgs.gov/) instead of GloVis. Example:

>
DOWNLOADABLE	ON_DEMAND	Landsat Scene Identifier	Sensor Mode	Station Identifier	Day/Night	WRS Path	WRS Row	Date Acquired
1	N	LE70260352003137EDC00	N/A	EDC	DAY	26	35	5/17/2003
1	N	LE70260352003121EDC00	N/A	EDC	DAY	26	35	5/1/2003
1	N	LE70260352003105EDC00	N/A	EDC	DAY	26	35	4/15/2003

### How to:

1. Define your Area of Interest (I like to get visual and then click Use Map)
1. Narrow your Date Range if applicable to when you have Water Quality Data samples
1. Select your sensor type (Data Set > Landsat Archive > check all applicable)
1. Change Cloud Cover to be Less than 10% (or not, but downloading and evaluating 100% cloud images is probably a waste of time)
1. Click Results
1. Now that the scenes are all in the Item Basket, click the image next to where it says "Click here to export your results"
1. Toggle Export type to "Non-Limited Results"
1. Toggle Format to "CSV"
1. Hit Export
1. Then you are emailed a link to the file. Download the ZIP and immediately rename the CSV with the LAKEID_whatever (I used LAKEID_sensor#). If you download another you may forget which region it the file belongs to. These are then placed into INPUTS > LS Metadata folder.
1. Change the Data Set to another sensor and repeat from step 6 as often as needed.

# Overview
* Reads WQ Data file
* Reads Coordinates
* Makes a list by selecting WQ sample dates which we have coordinates for
* Selects LS scenes which are within (+/-) a configurable amount of days from a WQ sample event
* Writes these scenes into an output file (Scene Order List.csv)

# Output
This script only produces the Scene Order List.csv file. This file is necessary to identify the LS scenes which need ordered, downloaded, and unpacked in preparation of the actual image processing.