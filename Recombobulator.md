# About
This script takes the aggregated selected masked processed lake image data values and filters out those failing the mask tests or containing all 0 values. It then matches these results back together with the original water quality data values. The output of this script is ready for statistical analysis.

# Required Data
* Scene Image List
* Aggregated.csv
* Water Quality Data File

# Overview
* Merges some data from Scene Image List into the Aggregated result
* Averages results from each sample site, by band
* Evaluates if the site passed both masks
* Drops 0 results
* Calculates ratio of non-null results by site
* Puts WQ sample values with the site average reflectance values
* Writes output file

# Output
The output of this script is the final output for the WQ Script. 
* recombobulated.csv is contained within the EXTRACTS directory