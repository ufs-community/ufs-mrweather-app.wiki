## 3/11/2020: Medium-Range Weather Application 1.0 

**Tag** ufs-v1.0.0

**Release Notes**

[A release description is provided here.](https://ufscommunity.org/index.html#/news/medrangeweatherapp)

**Known Bugs**

* NCEPLIBS-external and NCEPLIBS: (for both) If cmake finds netcdf and netcdf-fortran, it writes the correct log message to stdout, but later on says “Found NETCDF_LIBRARIES: [empty]“. This can be disregarded as long as cmake said beforehand that it found netcdf and netcdf-fortran.

* CIME: If a user sets STOP_OPTION as “nseconds” using xmlchange command, the stop time of the simulation is calculated incorrectly. Actually, it is a bug in buildnml and STOP_N needs to be divided by 3600 rather than 60.

* Also see Known Bugs for NCEPLIBS and NCEPLIBS-external.





