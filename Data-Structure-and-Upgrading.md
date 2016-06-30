This page describes where to place input data, and the overall folder structure. The structure of this project is designed to make reprocessing data simple. Any folder that is in all capitals indicates it can be deleted for a clean run.

List of starting folders:
* Inputs
* LOGS
* Scripts

Inside the Inputs directory is where two things happen. The primary thing is you need to place your inputs into their respective folders.
* Lake Shapes
* LS Images
* LS Metadata
* Sample Sites
* WQ Data

Additional output folders that will be created:
* CLIPPED
* EXTRACTS

These are generated as needed by Preprocessing.py. If you are working within a singular region, these AOI and Point files will be reused. If you wish to start a new region or change input data, then these folders should be deleted before beginning processing.

When you finish a run of data, it is wise to copy the data you wish to keep to another location and rename that folder. Then you can change your variable, and rerun as the scripts will overwrite existing outputs.

## Upgrading

The folder structure has been designed to allow only the contents of the Scripts directory to need updating. The files should be simple drag-and-drop replacment, *unless you have set custom parameters in variables.py*.