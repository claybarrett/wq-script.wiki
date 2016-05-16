About Preprocessing

This script began as a separate tool to compare the dates from WQ data with scenes from Landsat images. The resultant list of images which match an user-defined window of time before and after the WQ sample event is used to select which LS images to download for processing. This list was then incorporated into the next scripts, making a list like it produces non-optional.

Requirements:
WQ Data
with headers that are definable like so

LS Metadata
which you get from this neat trick