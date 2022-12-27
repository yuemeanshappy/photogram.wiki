### Overview
There are three approaches we can use to calibrate image colors.
* Use [darktable](https://www.darktable.org/install/) (GUI, free)
* Use [Adobe Lightroom](https://www.adobe.com/products/photoshop-lightroom.html) (GUI, paid)
* **(preferred)** Use [DCamProf](https://github.com/Beep6581/dcamprof) (command line) OR [ColorChecker Camera Calibration](https://calibrite.com/us/software-downloads/) (GUI, companied by XRite Color Checker) to create color profile. Then use [darktable-cli](https://darktable-org.github.io/dtdocs/en/special-topics/program-invocation/darktable-cli/) (command line version of darktable) to do color calibration.

The merits of the first two approaches are user-friendly since these two software are both graphical user interface and do not require any command lines knowledge. However, it might become very repetitive and boring if we have more than 10 sets of images that need to do color correction. (We need to click 10 times and wait for the results.)


### 1. Use darktable
Please refer to the youtube video [here](https://www.youtube.com/watch?v=K9R9b68UOFM&t=118s).\
2:30 - 3:30: Create a color profile from XRite Color Checker.\
12:00 - end: Apply the color profile to images.

### 2. Use Adobe Lightroom
Prerequisite software: XRite Color Checker Camera Calibration and Adobe DNG converter

**step 1: create a color profile**
* open Adobe Lightroom, click on `File` > `Plug-in Manager` > `add`
* navigate to `Library` > `Application Support` > `Adobe` > `Lightroom` > `Modules` > `XRiteColorCameraCalibration.Irplugin` > `Add Plug-in`
* click on the color chart, then `File` > `Export with preset` > Choose `Xrite presets` from the drop down menu
* name the profile and `export`

**step 2: apply the color profile to all images and export color-calibrated images**
* open Adobe Lightroom, select `Development`
* select the first photo, and choose the color profile created in the last step in `Basic` > `profile`
* select all photos and click `synchronize`, choose `Treatment & profile` and `color calibration`
* select all photos and click `File` > `Export`


### 3. Use command lines
**step1: create color profiles**
* [DCamProf](https://github.com/Beep6581/dcamprof)
* OR [ColorChecker Camera Calibration](https://calibrite.com/us/software-downloads/)

DCamProf installation on Mac Terminal meets some errors that cannot be fixed...

Use ColorChecker Camera Calibration software:
* Open the software, drag your image of color checker (.DNG OR .tiff)
* Click `Create Profile`, which will automatically detect the color checker in an image
* Rename the name of profile and save it (in .dcp format if using .dng image input, in .icc format if using .tiff image input)

**step2: do color correction**
[darktable-cli](https://darktable-org.github.io/dtdocs/en/special-topics/program-invocation/darktable-cli/) (command line version of darktable)
```{bash}
/Applications/darktable.app/Contents/MacOS/darktable-cli  input_image_dir xmp_file_dir output_image_dir --icc-file color_profile_dir   

# output image format does not support .DNG, .CR3, so use .tif as the output format
# could also set --width 5400 --height 3600 of the image
```



