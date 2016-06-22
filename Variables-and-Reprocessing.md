The design of the scripts allow user customization through variables and reduced processing time by reprocessing using intermediary outputs.

# Variables

Almost all methods for selecting data are programmed as variables, in the standalone `variables.py` file. This means that the user can customize the scripts to fit their own data inputs as well as configure a few key functions to compare the results and tailor the scripts for their region.

## Output File Names

You can change the names of output files to suit your preferences.
> '# Output from Preprocessing
> 'Image List': 'Scene Order List.csv'

> '# Preprocessing's Output
> 'Output_Name': 'Scene_Selection.csv

> '# Output of Recombobulated.py
> 'Final Output': 'recombobulated.csv'

## Input & Output Folders

Can be changed, but I typically move and rename the results I want to keep.

## Column headers

You could just change the headers in your files to match what the script is looking for, but if you have multiple files or expect to change datasets, it's simpler to change the variable to match your data.
> '# Headers from WQ file we wish to read
> wq_headers = {
> '#'lake id': 'WB_ID',
> 'id_header': 'Station ID',
> 'name_header': 'Station Description',
> 'date_header': 'Sample Date'
> }

> '# Headers from file we wish to read with coordinates
> coord_headers = {
> 'lake id': 'WB_ID',
> 'site_header': 'SITE_ID',
> 'name_header': 'DESCRIPTIO',
> 'lat_header': 'LATITUDE',
> 'long_header': 'LONGITUDE',
> '#'select_header': 'STUDY_AREA'
> }


> '# reading master/image list
> 'Code Header': 'Code',
> 'Scene Header': 'Scene Name',

## Evaluation Time Window

This is the amount of time, in days, +/- from a sample event that `Preprocessing.py` uses to select LS scenes. Set it to what is appropriate for your study area, or run your data with multiple time windows and compare results!
> 'date_allowance': timedelta(days=1),

## Sample Window Dimension

This sets the size of the sample window that gets passed to the `select_valules` module to extract pixel values surrounding a Water Quality Sample Site. This value is the number of pixels each side has, as it makes a square. The number must be an odd integer greater than 0.
> '# UTM Window size
> 'Sample Window Size': 3,   # Optional parameter, default is 3. Must be odd.

# Reprocessing

The sequential nature of the scripts...
Inputs have some "outputs"
Output Folder names in all caps to make easy to find
Particularly useful for evaluating the vars described above
