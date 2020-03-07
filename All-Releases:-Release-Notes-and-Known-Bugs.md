## 3/11/2020: Medium-Range Weather Application 1.0 

**Tag** ufs-v1.0.0

**Release Notes**

[A release description is provided here.](https://ufscommunity.org/index.html#/news/medrangeweatherapp)

**Known Bugs**
* Section 2.1 of the Users Guide does not refer to the tag name in the git clone command, it should be:

git clone https://github.com/ufs-community/ufs-mrweather-app.git my_ufs_sandbox -b ufs-v1.0.0


* CIME: If a user sets STOP_OPTION as “nseconds” using xmlchange command, the stop time of the simulation is calculated incorrectly. Actually, it is a bug in buildnml and STOP_N needs to be divided by 3600 rather than 60.

* Also see [Known Bugs for NCEPLIBS and NCEPLIBS-external tag ufs-v1.0.0](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/All-Releases:-Release-Notes-and-Known-Bugs).






