This step is optional if you are going to use darktable-cli to do color calibration.

1. Use Adobe DNG Converter (free) to convert .CR3 to .DNG
2. Use dnglab
```{bash}
cd photogram/
for file in ./test_data/*.CR3; 
	do dnglab convert $file dng_data/${file%.CR3}.DNG;
done
```
