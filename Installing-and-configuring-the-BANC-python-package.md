## Prerequisites
1. If using separate virtualenvs, follow step 1 in the prerequisites for FANC. Steps 2 and 3 can be ignored if you've already installed Visual Studio and HDF5 as part of a previous connectome setup.

## Install the `banc` package
1. Install the package via the cloned Git repo:
```
cd ~/repos  # or wherever you keep your repos
git clone https://github.com/jasper-tms/BANC-fly-connectome.git
cd BANC-fly-connectome
pip install -e .
```

2. Uninstall the nglui package and reinstall an earlier version. Otherwise importing fanc later won't work, as they've changed crucial parameter names in the 4.0 version.
```
pip uninstall nglui
pip install nglui=="3.7.2"
```

3. Install ipython using `pip install ipython`

4. Repair the link to the `banc` by entering:
```
rm banc
ln -s fanc banc
```

4. To interact with the package, use the lines:
```
ipython
import banc
```

5. Add your credentials to the `global.daf-apis.com-cave-secret.json` file in the `~/.cloudvolume/secrets` directory by copying the existing token to a   "brain_and_nerve_cord" variable. If working with FANC and the BANC, the file should look something like this:
```
{"fanc_production_mar2021": "<TOKEN>", "brain_and_nerve_cord": "<TOKEN>", "token":"<TOKEN>"}
```
6. Install `elastix` by running `pip install transformix`. If this is your first connectome package, additionally complete Steps 2-3 of the `elastix` section of the FANC install instructions.

7. Run `pip install scikit-image`. If this is your first connectome package, additionally complete Step 2 of the **Ensure colormip export runs properly** section of the FANC install instructions.

## Repair links 
1. Go to `/banc/transforms/transform_parameters` in the BANC repo folder in the GitBash terminal using `cd`
2. `rm brain`
3. `ln -s <most recent brain> brain`
4. Repeat Steps 2-3 for the vnc to create a vnc folder



