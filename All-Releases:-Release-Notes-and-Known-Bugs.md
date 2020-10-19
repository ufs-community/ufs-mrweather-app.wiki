## 10/06/2020: Medium-Range Weather Application 1.1.0 

**Tag** ufs-v1.1.0

**Release Notes**

[A release description is provided here.](https://ufscommunity.org/news/medrangeweatherapp_v1p1/)

**Known Bugs**

* Documentation only: In [this chapter](https://ufs-mrweather-app.readthedocs.io/en/ufs-v1.1.0/cime_overview.html) of the UFS MRW App v1.1.0 release, mentions of directory `SourceMods/src.fv3gfs` should actually be `SourceMods/src.ufsatm`.


## 3/11/2020: Medium-Range Weather Application 1.0 

**Tag** ufs-v1.0.0

**Release Notes**

[A release description is provided here.](https://ufscommunity.org/news/medrangeweatherapp/)

**Known Bugs**

* CIME: If a user sets STOP_OPTION as “nseconds” using xmlchange command, the stop time of the simulation is calculated incorrectly. Actually, it is a bug in buildnml and STOP_N needs to be divided by 3600 rather than 60.

* This release no longer works out-of-the box on the Jet and Hera platforms due to an upgrade of the computational environment. For a work around, see this https://forums.ufscommunity.org/threads/module-files-loading-problem-hera-and-jet.

* The NCEI data server for retrieval of raw initial conditions in GRIB2 format is offline. A solution was provided with the v1.1.0 release.

* Also see [Known Bugs for NCEPLIBS and NCEPLIBS-external tag ufs-v1.0.0](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/All-Releases:-Release-Notes-and-Known-Bugs).






