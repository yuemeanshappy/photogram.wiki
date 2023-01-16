## Automated pipeline scripts

Suppose you have several folders where each folder is corresponding to an object (or a species). In each folder there are hundreds of photos you just take. Before we jump into the scripts for automated photogrammetry pipeline, it is important for us to get the list of the names of these folders (which is stored in a txt file called `folder_name.txt`)and photos (which is stored in another txt file called `photo_name.txt`). 

```{bash}
# get the list of folder names
cd ./auto_photogram # the directory where you store all folders
ls -b1A >> folder_name.txt

# get the list of photo names
for i in `cat folder_name.txt`; do cd ./auto_photogram/${i} && ls *.CR3 | sed -e 's!.CR3!!' >> photo_names.txt; done
```

That's it. Now we need to create a color profile that will be used in color calibration. All you need is 1)a photo that includes a color checker, 2)a free software called `colorchecker passport` and 3)drag the photo into the software to create a color profile in `dcp` or`.icc` format.

Ok. You are all set and are ready to use the scripts below to began your automated photogrammetry journey.

```{python}
# 1. use darktable-cli to do color calibration
for i in `cat folder_name.txt`
    do cd ./auto_photogram/${i} && ls *.CR3 | sed -e 's!.CR3!!' >> photo_names.txt && 
    for j in `cat photo_names.txt`
        do /Applications/darktable.app/Contents/MacOS/darktable-cli  ./auto_photogram/${i}/${j}.CR3 ./auto_photogram/${i}/${j}.CR3.xmp ./auto_photogram/${i}/after_calibrations/${j}_calibrated.tiff --icc-file ./auto_photogram/0715.dcp
    done
done
# photos after calibration will all be stored under after_calibration folder

# 2. cluster images using a python script, do focus stacking using helicon focus and then do photo resize using `brew install imagemagick`
for i in `cat folder_name.txt`
    do python3 cluster_photos_by_time_intervals.py -i ./auto_photogram/${i}/after_calibrations -o ./auto_photogram/${i}/photo_cluster &&
    python3 helicon_focus.py -i ./auto_photogram/${i}/photo_cluster -o ./auto_photogram/${i}/after_focus_stacking &&
    cd ./auto_photogram/after_focus_stacking && ls -b1A | sed -e 's!.tiff!!' >> stacking_names.txt &&
    for i in `cat stacking_names.txt`
        do convert ./auto_photogram/after_focus_stacking/${i}.tiff -resize 5300x3500! ./auto_photogram/after_focus_stacking/${i}.tiff
    done
done
# ! is to force resizing to the same dimension setting (by changing the original aspect ration)
```

### A python or bash script with some checkpoints 
