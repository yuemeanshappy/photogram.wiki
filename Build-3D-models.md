Build 3D models using Agisoft MetaShape

# Overview
**1. build mask:** mask the background so that the background would not interrupt the image alignment process\
**2. align photos:** align photos according to the camera positions\
**3. build mesh:** build the structure/skeleton of the object\
**4. build texture:** add color and texture to the physical structure\
**5. scale model based on marks**\
**6. export model and sharing**

# Preparation
- A colorful color checker and a black/white color checker for color calibration\
In this example, we use X-Rite ColorChecker Passport Photo 2 as the color checker

- A set of photos from different angles, rotations and focus distances\
Here, we use *Pedicularis cranolopha* as an example. We took images from three angles (top-down, horizontal and bottom-up), roughly 60 rotations per angel and around 5 images per rotation to cover the whole focus distances.

# Procedures
## 1. remove background of images (build masks on the background)
There are two ways to remove background of images. 
- **Use batch process in Adobe Photoshop**\
We can fill the object in white color and fill the background with black color. This method works pretty well for single image, but will usually fail (cannot capture the flower) in batch process.
 
- **Use masking function in Agisoft MetaShape by following the steps bellow**\
This approach requires images to be in the same size and the same resolution. Therefore, we can use Photoshop to resize the images (dimensions: 5400 * 3600, resolution: 1520 * 1520, why? because the raw file has the similar size of dimensions and the same resolution )and set the output file format as tiff. 
IMPORTANT: need to choose the correct profile when open the dng file in Camera raw and use this and embed profile when save image. The color profile in red square should be the same.
<img src="https://github.com/yuemeanshappy/photogram/blob/main/images/photoshop.png" width="250" height="150">
<img src="https://github.com/yuemeanshappy/photogram/blob/main/images/photoshop_profile_choice.png" width="250" height="150">

### 1. get the size and dimension of raw images
```{python}
# install library
pip3 install PyExifTool

# check the size and dimension of raw images
import exiftool
with exiftool.ExifTool() as et:
    metadata = et.get_metadata('/path/to/RAW.DNG')
print(metadata)
````
### 2. use Photoshop to resize the image and set the output file format as tiff
**a. Create actions to batch process images**
* Click `actions` > `create new actions` > name the action (e.g. resize) > `begin recording `
* `image size` > fill `fit to` with the drop down menu `custom` > set the width and height `dimensions` and set the unit as `pixels` > set the `resolution`> set the `resample` as `automatic`
* `save` images as `tiff` in a new file directory or within the same directory\
**b. Batch process images**
* Click `File` > `Automate` > `Batch` > select the input file source and output file source > `OK`

### 3. Use Agisoft Metashape to build mask
* select any one of the output images and fill it with black in Photoshop (`Select all` > `Fill` > `Black`) and name it as background.tiff
* open agisoft metashape and add all images that we are going to use
* select one of the image and `File` > `Import` > `Import mask`
* select `method` as `background`, `operation` as `replacement`, set the tolerance value between 40-60, click `apply to selected image`
* check the mask created in the photo panel
* if it works, then use the same setting in step d and apply it to all images. if it does not work, then reset the tolerance value
 (the final version of the mask would be: the object is in white and the background is in black, black part is the masked part and would not participate in photo alignment)
 
## 2. Align photos

### 0. initial tweaks
In order to get acuurate thin structures (such as petal margin) in the mesh, we need to activate the visibility consistent mesh fuction in `Preferences` > `Advanced` > `Tweaks` > `Add` > Parameters with `BuildModel/tvl1_mesh` and select the value as `false`, `BuildDepthMaps/pm_enable` and select the value as `false`

### 1. align photos
Go to `Workflow` > click `align photos` > put the `accuracy` on `high` > in the section `Advanced`, do **NOT** check Generic preselection(since the function will align photos firstly in low accuracy to cut down the time, when we do not select this function, the images can be correctly aligned and the time is not significantly increased) > set the tie point limit as `15,000` > select `Apply masks to key points` > click OK.

### 2. alignment ajustment
* `Model` > `Gradual selection` > `reconstruction uncertainty` > set the threshold value as 10 (the larger the number, the worst the alignment will be) > delete selected points
* Go to the `reference` panel > click `optimize camera` button > select all cameras except the last two > click OK (this will adjust the position of all cameras based on certain algorithum)
* `Model` > `Gradual selection` > `project accuracy` > set the threshold value as 10 (the larger the number, the worst the alignment will be) > delete selected points
* `Model` > `Gradual selection` > `reprojection error` > et the threshold value as 1 > delete selected points
* use selection tool and manually delete points

Notes:\
For 134 images, there would be 20 min for photo alignments. (Mask building can significantly improve the alignment speed! Otherwise, might need 1 hour to align photos with background)

## 3. Build mesh
Go to `workflow` > click `build mesh` > set `source data` as `depth maps` > set `quality` and `face count` as `high` > set `depth filtering` as `moderate`> in the advanced section, select `calculate vertex color` > click  `ok`\
(We can smooth the mesh although I think there is no significant difference before/after smoothing process. Also, we can fill holes by `Tools`>`Mesh`>`close holes`. If the hole is too large, there is another way as said in the manual that we need to build dense cloud between photo alignment and mesh building, and set one of the parameter as certain value so that the software will automatically build a mesh without holes)

Notes:\
For 134 images, there would be roughly 50min to build the mesh. (Mask building can significantly improve the alignment speed! Otherwise, might need 16 hours to build the mesh. crazy!!)

## 4. Build texture
Go to `workflow` > click `build texture` > use the default setting and click ok
  
## 5. LAST STEP! scale the model based on the markers
Randomly choose three images. Clik the image > Add markers on the start and end side of the ruler > Select the markers (e.g. point1 and point2, point3 and point4, point5 and point6) in the marker panel at the same time > add scale bar > set the distance between two markers > `update tranform`

## 6. Export model and sharing
* Go to `File` > `Export` > `Export model` > choose `obj` or `ply` extension and `Save` > Select `Export Texture` as JPEG and export vertex color as well.
* Upload ply file in github and copy the URL. Open URL in [Online 3D Viewer website](https://3dviewer.net/). Share with Link or Embedding code from the website.
* Or upload obj, mtl and jpg file to [sketchfab](https://sketchfab.com/) and edit the 3D setting (set `shadeless` in `shading` and set `off` in `vertex color`)


# Reference
Leménager, M., Burkiewicz, J., Schoen, D.J., Joly, S., 2022. Studying flowers in 3D using photogrammetry. New Phytol. nph.18553. [https://doi.org/10.1111/nph.18553](https://nph.onlinelibrary.wiley.com/doi/full/10.1111/nph.18553)
