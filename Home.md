In order to use WQ Script Tools, you need the [required software](https://github.com/claybarrett/wq-script/wiki#required-software) installed and the [required data](https://github.com/claybarrett/wq-script/wiki#required-data) put in the right place. Then either call the scripts from the command line, or open them in your IDE and run them from there.

## About
This project is the result of my thesis work to find a series of needles in various haystacks. It automates the process of comparing Landsat image dates with water quality sample dates to select those to download. Once downloaded it cycles through each image and performs radiometric correction while clipping the image down to just the lake. These clipped and corrected images are then evaluated for a series of masks before sample windows are extracted around each water quality sample site's coordinates. Finally these extracts are aggregated, masks permitting, and linked back to the water quality data. The final output is ready for statistical analysis.

## Required Software:
* ArcMap 10.2 or 10.3
* Python (2.x, which comes installed with ArcMap)
* A good text editor (I like [PyScripter](https://sourceforge.net/projects/pyscripter/))

## Required Data
As a part of my [thesis research](http://www.mdpi.com/2073-4441/8/6/257), all data inputs utilized were freely available. If you'd like to study water quality in Oklahoma, then this describes exactly where to get your inputs. Any other region can be substituted if you can find the data, and then change what the script is expecting to find (in the variables.py file).
* [OWRB Lake Shapes](http://www.owrb.ok.gov/maps/data/layers/surface_water/OWRB_Lakes.zip)
* [OWRB BUMP Sample Sites](http://www.owrb.ok.gov/maps/data/layers/surface_water/BUMP_Lake_Sites.zip)
* OWRB BUMP Water Quality Data: some of this is available on the [OWRB Website](http://www.owrb.ok.gov/quality/monitoring/bump/pdf_bump/Current/Lake_Sites.html), but very difficult to get. From that link, you have to select each lake, which takes you to a PDF, then select each site from the tiny map in top right, which leads you to a data viewer from which you can export, screen by screen, some of the data. There's frequently missing or wrong links in the pdf maps. Instead I recommend making an appointment with the OWRB to download directly from their database. I got the whole database (25 years) zipped in less time than it took to get one lake through the web.
* Landsat scene dates for your area from [EarthExplorer](http://earthexplorer.usgs.gov/) (see how [here](https://github.com/claybarrett/wq-script/wiki/Preprocessing#how-to)). Currently these scripts have been tested for LS5 & 7. LS8 integration is going to take some time due to the changes in bands.

## Overview
There are 4 scripts developed originally to portion out the work. It works sequentially, processing every image in each task before moving on to the next task. This means if you would like to reprocess data with different parameters, you can easily (just move your results to another location so it doesn't overwrite them). Additionally, almost all variables are contained within the variables.py file, making customization of parameters simple.
### [Preprocessing](https://github.com/claybarrett/wq-script/wiki/Preprocessing)
Compares the dates in the Bump WQ Data and Landsat scenes for matches within a customizable time range. The output from this script is a "scene order list" which tells you which scenes to order/download from Glovis.
### [ImageReadAndClip](https://github.com/claybarrett/wq-script/wiki/ImageReadAndClip)
Here the list of images to work on and some prerequisite data are generated. Starting from the "scene order list", it makes a list of LS images to seek out. It then makes a rough box polygon to clip out each lake with, a shapefile with all the WQ sample points, and seeks out and reads the LS metadata file. If all of those things are achieved, each image with matched BUMP sample events will have those lakes clipped out of the image.
### [CorrectClips](https://github.com/claybarrett/wq-script/wiki/CorrectClips)
With the data needed to correct images collected and the LS images cut down to a manageable size, the image processing begins. Each image is converted from DN to Radiance to Reflectance (except for the thermal band), and then atmospherically corrected. NDWI and Cloud masks are calculated before values are selected from sample windows around each BUMP sample site. These are then aggregated into a single result file.
### [Recombobulator](https://github.com/claybarrett/wq-script/wiki/Recombobulator)
This script puts the aggregated result from the processed LS files back together with the BUMP Water Quality data. The final result is ready for statistical analysis.