## Photogrammetry
### What is photogrammetry?

### How do we use photogrammetry to build 3D models?

## Color calibration
### What is color calibration?

### What methods we can use to do color calibration?

## Focus stacking
### What is focus stacking?

### What methods we can use to do focus stacking?

## Point cloud, mesh and texture in 3D models
### point cloud

### mesh

### texture

### color
Colors of 3D models can come from two sources: vertex color or texture color.\
![vertex color on and off comparison](https://github.com/yuemeanshappy/photogram/blob/main/images/with%20and%20without%20vertex%20color.gif)

## 3D model formats
### ply format

### obj format
`.obj` is another commonly used format for 3D models. It is usually accompanied by another two files: a `.mtl` (material template library)file and an image file (`.jpg`, `.dng`, etc.).
- **obj file**\
obj file stores two types of information: 1) coordinates of geometric vertices in 3D models and pixels in a texture image; 2) the corresponding relationship between a geometric vertex and a pixel. 

    If you open a obj file in a text edited software, you will find each line will start by one or two letters. `v` stands for geometric vertex and will be followed by three numbers which record the values of x,y,z coordinates of this vertex. If you choose to output the color of each vertex, then there will be another three numbers after xyz values, which are the RGB values. `vn` stands for vertex normal which is a directional vector that is associated with the vertex and is perpendicular to the vertex. `vt` stands for pixels in texture and will be followed by two numbers that record values of u,v coordinates of this pixel (here we use uv instead of xy to distinguish pixel with vertex). Up to now, we have introduced the first type of information that we can read from a obj file.

    Next, if a line starts with `f`, then this line records the corresponding relationship between a geometric vertex (v) and a pixel(vt). Each line will record the relationship of three sets of points(`v/vt`) and will be something like this: v1/vt1 v2/vt2 v3/vt3. The value of v1 is the ordered number of geometric vertices and the value of vt1 is the ordered number of pixels. This corresponding relationship will be recorded repetitively. 

    In summary, with `f`, we can correlate the actual color in a pixel with the color of a vertex. The process of mapping an image to a 3D model is called **UV mapping**.

- **mtl file**\
mtl (material template library) file just stores three values. `Ka`: ambient color which represents the shading, `Kb` diffuse color which represents the diffuse reflection, and `Ks` specular color which also represents the specular reflection.

## References
- Learning 3D. SketchFab. https://help.sketchfab.com/hc/en-us/articles/360017787651
- Wavefront .obj file. Wikipedia. https://en.wikipedia.org/wiki/Wavefront_.obj_file#Material_template_library
- UV mapping. Wikipedia. https://en.wikipedia.org/wiki/UV_mapping
