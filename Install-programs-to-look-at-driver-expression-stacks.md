## Install Fiji
1. [Download Fiji](https://imagej.net/software/fiji/downloads)
2. Unzip Fiji into your Program Files folder
3. Create a Start Menu shortcut to the `.exe` file in the Fiji folder. This file is how you run Fiji.

## Install Napari
1. Create a new virtualenv for napari using the `mkvirtualenv <name>` command in GitBash
2. Install napari in the new virtualenv by running these commands:
```
pip install napari[all]
pip install napari-itk-io #Used to read .nrrd files
```
   * If you also want to be able to open a collection of .tif files, install `napari-ome-tif-reader` from [this GitHub repo](https://github.com/jasper-tms/napari-ome-tiff-reader)

3. To run napari, just type `napari` in GitBash

## Typical Workflow
1. Download a ZIP file of the `.ltm` from FlyLight
2. Extract the ZIP then open the `.ltm` in Fiji
3. Image -> Color -> Split Channels
4. Close the red channel window (the first that pops up)
5. File -> Save As -> Nrrd ...
6. Open the `.nrrd` file in Napari

