# About Preprocessing

This script began as a separate tool to compare the dates from WQ data with scenes from Landsat images. The resultant list of images which match an user-defined window of time before and after the WQ sample event is used to select which LS images to download for processing. This list was then incorporated into the next scripts, making a list like it produces non-optional.

# Required Data:
* WQ Data - must include unique identification information about each lake (used to find these records through the rest of the scripts)
* WQ Sample Point Coordinates - OWRB has a list of sample site coordinates, identified by aggregating LAKEID and SITEID
* LS Metadata - 
which you get from this neat trick

# Overview
* Reads WQ Data file
* Reads Coordinates
* Makes a list by selecting WQ sample dates which we have coordinates for
* Selects LS scenes which are within (+/-) a configurable amount of days from a WQ sample event
* Writes these scenes into an output file (Scene Order List.csv)

# Output
This script only produces the Scene Order List.csv file. This file is necessary to identify the LS scenes which need ordered, downloaded, and unpacked in preparation of the actual image processing.