# About
This script is the bulk of the image processing. Rather than rely on a list of work to be done, this script attempts to process all folders found within the input directory. The output of this script is a basic listing of the extracted data values, without any logic applied to remove undesired data.

# Required Data
* metadata.pickle
* Solar Distance File (d.xcl is provided in this package)
* CLIPPED folder, containing the output from ImageReadAndClip.py

# Overview
* Reads inputs
* Converts images to radiance, B6/thermal to Kelvins
* Optionally converts DNmin to reflectance for use in COST-DOS
* Converts images from radiance to reflectance
* Create NDWI mask
* Create cloud mask
* Extract values from pixels surrounding each sample site from corrected reflectance image
* Aggregate all extracts into a single output (Aggregated.csv)

# Outputs
Two places for outputs from this script. Image processing continues in the CLIPPED directory with masks and radiometric correction, but then selection of values moves outputs to the EXTRACTS directory.
* rc images in CLIPPED
* crc images in CLIPPED
* NDWI mask in CLIPPED
* Cloud Mask work held in CLOUD MASK within CLIPPED, but final result is loose in CLIPPED
* EXTRACTS directory
* Selected values - by SITEID, dbf file, within each folder in EXTRACTS
* Aggregated.csv - contains result of the script: each selected value, by band, and the mask result.