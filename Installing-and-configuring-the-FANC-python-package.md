## Prerequisites
1. Run the following lines in the GitBash terminal while connected into your desired virtual environment to install the required packages for `tables`:
```
pip install Cython
pip install numexpr
pip install numpy
pip install packaging
pip install py-cpuinfo
pip install vtk
```
2. Install the most recent version of Visual Studio Build Tools using the [Visual Studio Installer](https://visualstudio.microsoft.com/visual-cpp-build-tools/) by checking the 'Desktop development with C++' workflow during install.

3. Install [HDF5](https://www.hdfgroup.org/solutions/hdf5/)

## Install the `fanc` package
1. The best way to do this is to install the package via a cloned Git repo. To do so, follow these steps in a GitBash terminal:
```
cd ~/repos  # or wherever you keep your repos
git clone https://github.com/htem/FANC_auto_recon.git
cd FANC_auto_recon
pip install -e .
```
2. Uninstall the `nglui` package and reinstall an earlier version. Otherwise importing fanc later won't work, as they've changed crucial parameter names in the 4.0 version.
```
pip uninstall nglui
pip install nglui=="3.7.2"
``` 
3. Use the following lines in Bash to begin working with `fanc`:
```
py
import fanc
```
4. Add your credentials using the command: `fanc.save_cave_credentials("THE API KEY YOU COPIED")`

## Install `elastix`
1. Run `pip install transformix`
2. Download ZIP of elastix from the [releases page](https://github.com/SuperElastix/elastix/releases)
3. Extract the ZIP file to a folder of your choosing
4. Add the folder location to the "Path" System Environmental Variable. 

## Ensure colormip export runs properly
1. Run `pip install scikit-image`
2. Go into Python then run the following commands:
```
import flybrains
flybrains.download_jrc_vnc_transforms()
flybrains.register_transforms()
```

## Additional resources
[Install instructions from FANC Git](https://github.com/htem/FANC_auto_recon)
 
