### To obtain, compile, and run the WAM-IPE, please follow the following steps on Cheyenne. 
```
git clone --recursive https://github.com/NOAA-SWPC/GSMWAM-IPE.git
cd GSMWAM-IPE/NEMS
gmake -j8 app=coupledWAM_IPE_SWIO build
cd ..scripts/compsets
./submit.sh cheyenne.config
```
### To change the NetCDF model output parameters, please modify the swio.ipe.rc and swio.wam.rc files under GSMWAM-IPE/scripts/compsets/parm folder. 

### To change the output cadence, please modify the file swio.config under GSMWAM-IPE/scripts/compsets/config. The numbers in the file are in second. 