# Download/clone:
### master branch
```
git clone --recursive https://github.com/NOAA-SWPC/GSMWAM-IPE.git
```
### 'my_feature' branch/tag:
```
git clone -b my_feature --recursive https://github.com/NOAA-SWPC/GSMWAM-IPE.git
```

# Build
```
cd GSMWAM-IPE/NEMS
```
### Coupled WAM-IPE
```
gmake -j app=coupledWAM_IPE build
```
### Standalone WAM
```
gmake -j app=standaloneWAM build
```
### Standalone IPE
```
gmake -j app=standaloneIPE build
```

## To clean/distclean
```
gmake -j app=standaloneIPE clean
gmake -j app=standaloneIPE distclean
```
You may also clean/distclean individual components by adding the `_<COMPONENT>` suffix to the Makefile target.
For instance, to distclean WAM before rebuilding GSMWAM-IPE, you may type:
```
gmake -j app=coupledWAM_IPE distclean_WAM
```

## Working with submodules
When switching to a different branch in GSMWAM-IPE make sure to update all included submodules:
```
cd GSDWAM-IPE
git submodule update --recursive
```

# Run
The current WAM-IPE scripts can be used to run GSMWAM-IPE coupled and standalone WAM or IPE.
These scripts have been ported to GSDWAM-IPE branch [wam-ipe_scripts](https://github.com/NOAA-SWPC/GSMWAM-IPE/tree/wam-ipe_scripts), in the `GSDWAM-IPE/scripts` subdirectory.

**NOTE:** The SWPC mediator _only_ supports ESMF coupling fields whose data is distributed over _one_ Decomposition Element (DE) on the local Persistent Execution Thread (PET). This means that data associated with each imported and exported field should be distributed over the mediator's MPI tasks in a 1:1 fashion. This is ensured by setting `NPROCMED` at least equal to the maximum between `NPROCIPE` and `NPROCWAM` in your compset script before running a coupled simulation.
