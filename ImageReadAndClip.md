About
This script reads a list of scenes and prepares each scene for processing by reading the DNmin value and extracting just the lake area of interest from the scene.

Required Data
*note that Preprocessing not req
The Scene Image List (default named Scene Order List.csv) is a list of scene codes, site ids, site names scene names, and scene dates which will be processed. Example:
`Code	Site ID	Site Name	Scene Name	Scene Date
120400010070-01	1.204E+11	['Webbers Falls Reservoir']	LT50270352009200PAC01	7/19/2009
120400010070-02	1.204E+11	['Webbers Falls Reservoir']	LT50270352008294PAC01	10/20/2008
`
Lake outlines
Coordinate points
LS Scene Metadata file

Overview
read master list
boxes
points
read metadata
make pickle

Outputs
Boxes
point file
Metadata.pickle