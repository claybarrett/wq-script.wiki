# About
This script reads a list of scenes and prepares each scene for processing by generating some shapefiles for processing, reading the metadata files, and extracting just the lake area of interest from the scene.

## Required Data
NOTE: The previous script, Preprocessing, is not required to run the rest of the scripts. However, you will have to provide your own master list/Scene Image List of images for processing as an input for this script. Also, that list was designed to be a guide for which scenes need downloaded from GloVis. You can always download scenes you want processed, and then make the list if you prefer (see sample format below).

* The Scene Image List (default named Scene Order List.csv) is a list of SCENE CODEs, SITE IDs, SITE NAMEs, SCENE NAMEs, and SCENE DATEs which will be processed. 
Example:
>
Code	Site ID	Site Name	Scene Name	Scene Date
120400010070-01	1.204E+11	['Webbers Falls Reservoir']	LT50270352009200PAC01	7/19/2009
120400010070-02	1.204E+11	['Webbers Falls Reservoir']	LT50270352008294PAC01	10/20/2008

* Lake Outline shapefiles containing LAKEIDs
* Coordinate Points shapefile containing SITEIDs and geographic coordinates
* LS Scene Metadata file should be present in each LS scene you download

## Overview
A brief outline of what tasks this script performs.
* Read Scene Image List - uses the unique identifiers SCENEID and LAKEID to select images and lakes for processing
* Create Lake Boxes - cycles through each scene and clips out a generic box around the lake shapefile (using arcpy.MinimumBoundingGeometry_management). If these exist, they are not remade.
* Create Point Files - cycles through each lake selected and creates a shapefile with all its water sample site coordinates.
* Read Metadata - for each lake selected, find and read the relevant metadata into a dictionary
* Get DNmin value - for each scene, scan for the lowest pixel value with 100 occurances
* Clip Scenes - each selected scene is clipped (using arcpy.Clip_management) using the Lake Boxes
* Make Pickle - the metadata dictionary is saved as a pickle, which is a Python format for saving variables. This saves time saving and reading this variable in between scripts. 

## Outputs
The first outputs are stored in the Inputs directory, since they can be reused for subsequent script runs. The clipped scenes are given their own directory. The metadata.pickle file is stored within the clipped scene directory.
* Lake Boxes 
* Point Files
* CLIPPED
* metadata.pickle with DNmin