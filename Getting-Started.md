The instructions on this page will enable you to build and run a simulation with initial conditions from August 29, 2019, during Hurricane Dorian. The simulation is configured for a C96 (~100km) resolution and will run for 2 days. The code base includes [the UFS Weather Model](https://github.com/ufs-community/ufs-weather-model/wiki), with pre- and post-processing, running in the Common Infrastructure for Modeling Earth (CIME) workflow.

More detailed and general instructions are available in the [Medium-Range Weather Application Users Guide](https://ufs-mrweather-app.readthedocs.io/en/latest/). If you have trouble with any of the commands in this section, it is a good idea to check the "Workflow Quick Start" section of the Users Guide for troubleshooting tips.

## 1. Download the Source Code

To download the Medium-Range Weather Application, with externals pointing to its constituent components, go to your $HOME directory and enter:

```
$ git clone https://github.com/ufs-community/ufs-mrweather-app.git my_ufs_sandbox
```

Then, to get the components:

```
$ cd my_ufs_sandbox
$ ./manage_externals/checkout_externals
```
 
## 2. Prepare to Build

[See this link to determine the level of support for your platform and compiler](https://github.com/ufs-community/ufs/wiki/Supported-Platforms-and-Compilers).

There are a number of prerequisite libraries that must be installed before building and running this application. If you are running on a pre-configured platform, those libraries are already installed on your system, and there will be an input data directory with the sanmple data for this experiment all prepared. You can skip ahead to the Create a Case step.

If you are not running on a pre-configured platform, you will need to build the required libraries and download the data. The [NCEPLIBS-external wiki page](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki) is the starting point for building the libraries.

Once you have the prerequisite libraries built, you need to set an environment variable that tells the workflow where to find them. If you followed the NCEPLIBS-external instructions page, the directory with required libraries should be:

```
$ export NCEPLIBS_DIR=$WORK/NCEPLIBS-ufs-v1.0.0.beta04
```

You will also need to create directories for inputs and outputs. Feel free to put these directories in other locations. Note that the UFS_INPUT environment variable needs to have a sub-director called input_data.

```
$ mkdir -p $HOME/scratch
$ mkdir -p $HOME/inputs/ufs_inputdata
$ export UFS_SCRATCH=$HOME/scratch
$ export UFS_INPUT=$HOME/inputs
```

Finally, set your project ID.
```
$ export PROJECT=[Project ID]
```

## 3. Create a Case

The next step is to set up a case. The create_newcase command creates a case directory containing the scripts and XML files to configure a case for the requested resolution, component set, and machine.

First change into the scripts directory:
```
$ cd $HOME/my_ufs_sandbox/cime/scripts
```

If you are running on a pre-configured platform:
```
$ ./create_newcase --case DORIAN_C96_GFSv15p2 --compset GFSv15p2 --res C96 --workflow ufs-mrweather  
```


If not, you'll need to set your input data location with a couple of extra arguments:
```
$ ./create_newcase --case DORIAN_C96_GFSv15p2 --compset GFSv15p2 --res C96 --workflow ufs-mrweather --input-dir $UFS_INPUT
```

The compset setting specifies the choice of atmospheric physics package (read more about the different options in the [Medium-Range Weather Application Users Guide](https://ufs-mrapp.readthedocs.io/en/latest/index.html)). The workflow setting does not include post-processing, which translates the model outputs into the GRIB2 format on pressure levels. Model outputs are in NetCDF format on model levels.
    
Next you will create the scripts needed to run the model, and also the model namelist files:

```
$ cd DORIAN_96_GFSv15p2
$ ./case.setup
```

Now you can build:

```
$ ./case.build
```

## 4. Run the Test Case

You'll need to modify the length of the run in `env_run.xml`. The default is 5 days. To set the run to 2 days:

```
$ ./xmlchange STOP_OPTION=nhours,STOP_N=48
```

You will also need to change the start date:

```
$ ./xmlchange RUN_STARTDATE=YYYY-MM-DD
$ ./xmlchange START_TOD=AS_SECOND
```

TODO: PROB HAVE TO DOWNLOAD THE INPUT DATA AND SCRIPTS FOR THIS CASE.

Now you can run:

```
$ ./case.submit
```
    
## 5. Check Your Results

TODO: INSTRUCTIONS FOR HOW TO PLOT RESULTS.

To find your results:

To plot your results:

Compare your results with the following plots:

