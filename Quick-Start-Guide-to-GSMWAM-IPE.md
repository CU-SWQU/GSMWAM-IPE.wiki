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

For instructions on how to build standalone IPE please see the [IPE Quick Start Guide](https://github.com/NOAA-SWPC/IPE/wiki/IPE-Quick-Start-Guide).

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
When switching to a different GSMWAM-IPE branch with `git checkout` make sure to update all included submodules:
```
cd GSMWAM-IPE
git submodule update --recursive
```

## Building in debug mode
GSMWAM-IPE and its components can be built in debug mode by adding the following component-specific settings to the `*.appBuilder` files for NEMS, IPE, and WAM, respectively. 

```
NEMS_BUILDOPT=DEBUG=Y
IPE_MAKEOPT=DEBUG=Y
WAM_MAKEOPT=DEBUG=Y
```

For instance, to build the coupled WAM-IPE system in debug mode, the `coupledWAM_IPE.appBuilder` file should look as follows:

```
# Coupled WAM-IPE
#
## NEMS Application Builder file

COMPONENTS=( WAM IPE )

NEMS_BUILDOPT=DEBUG=Y
IPE_MAKEOPT=DEBUG=Y
WAM_MAKEOPT=DEBUG=Y
```

# Run
The current WAM-IPE scripts can be used to run GSMWAM-IPE coupled and standalone WAM or IPE.
These scripts have been ported to GSMWAM-IPE branch [wam-ipe_scripts](https://github.com/NOAA-SWPC/GSMWAM-IPE/tree/wam-ipe_scripts), in the `GSMWAM-IPE/scripts` subdirectory.

**NOTE:** The SWPC mediator _only_ supports ESMF coupling fields whose data is distributed over _one_ Decomposition Element (DE) on the local Persistent Execution Thread (PET). This means that data associated with each imported and exported field should be distributed over the mediator's MPI tasks in a 1:1 fashion. This is ensured by setting `NPROCMED` at least equal to the maximum between `NPROCIPE` and `NPROCWAM` in your compset script before running a coupled simulation.
