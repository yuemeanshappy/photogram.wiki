Images clustering is based on time intervals. The time interval within each rotation is shorter than the time interval between two rotations. In this way, we can cluster images based on rotations (0° - 360°)and angels (top-down, horizontal and bottom-up). 

More specifically, we use [ExifTool](https://exiftool.org) to extract the timestamp of photos, set time intervals by **either** of these two criteria:
1) setting manual threshold
2) fitting them into gmm distribution.
