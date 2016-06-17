# About
This script reads a list of scenes and prepares each scene for processing by reading the metadata and extracting just the lake area of interest from the scene.

## Required Data
NOTE: The previous script, Preprocessing, is not required to run the rest of the scripts. However, you will have to provide your own "master list" of images for processing as an input for this script.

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
* read master list
* boxes
* points
* read metadata
* make pickle

## Outputs
* Boxes
* point file
* Metadata.pickle