Code is never done. Here's a prioritized list of planned improvements:

## High Priority
* Support the new Landsat file naming convention. Probably should detect format, and decode both: [old](http://landsat.usgs.gov/naming_conventions_scene_identifiers.php) [new](http://landsat.usgs.gov/landsatcollections.php#product)
* Does that change the metadata file name too?
* Separate the COST and DOS processing so they can both be turned off. This will enable LS8 images (already corrected) to be used by the scripts without a major overhaul
* Test cases

## Should get to eventually
* Custom array count function (instead of ArcMap's RAT)
* Clean up cloud_mask

LS8 support
* The bands are different than LS5/7, so detecting and processing will need changed
* Images come corrected, can we uncorrect them and then use COST/COSTDOS to compare with LS5/7 images (unless there's literature to support the corrected LS8 images are equivalent)

## Wish List
* Dictionary for storing the fate of each scene as it goes through processing
* Support unpacking the tar and zip files that LS images come as