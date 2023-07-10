## TRIPpy workflow

As indicated in the examples, `python TRIPpy.py` executes the simulation following the configuration set in `namelist.input`. Although it is not mandatory, the simulation files are typically organised in three directories: 
```
└── data
    ├── forcings
    ├── params
    └── output
``` 
If your experiment includes more than one simulation, subdirectories within the three directories named with the simulation name is recommended. For instance, in the provided examples we used `regional` and `global`.

The model simulation key steps are:
1. Read the configuration from the `namelist.input` file, and writes the `namelist.output` in the `output` directory. `namelist.ouput` includes all the configuration variables defined in `namelist.input` along with those variables that adopt default values as they were not defined (if any).
2. Load the river network and related parameters from the `params` directory. If preprocessing is activated (`preproc = True`) in `namelist.input`, then the related parameters are calculated and stored in the same directory. The preprocessing usually takes longer than the simulation itself. If you plan to run more simulations using the same river network, you can deactivate it (`preproc = False`) and the model will load the river network related parameters from `params_ofile`.
3. Run the spinup. The rivers are empty at the start. To generate a reasonable initial state of river flow, it is recommended to run at least one year of spinup. It is done by setting `spinup_years`>0 and `spinup_cycles`>0. To run the spinup, the model loads forcing files from the `forcings` directory and simulates the river flow. The spinup outputs are stored in the `output` directory.  
4. Run the simulation. The model loads forcing files from the `forcings` directory and simulates the river flow. The spinup outputs are stored in the `output` directory. 

The key part of the configuration and basic information about the outputs is displayed on the screen.

## Output grid
Forcings and parameters not necessarily share the same grid. Output files adopt the grid of the river network, i.e., in steps (3) and (4) of the model workflow, the forcings are regridded to the parameters grid by applying the nearest-neighbour interpolation.

## IO (Input/Output) files
For gridded data (forcings, parameters, and outputs), NetCDF is the only supported format.

### Forcings
* The forcing files must include a variable named `runoff_flux` expressed in [kg m<sup>2</sup> s<sup>-1</sup>] with latitude, longitude, and time as varying dimensions. 
* TRIPpy is ready to load one file per year of simulation. If you have daily or monthly forcings, aggregate them on annual basis using [cdo](https://www.met.reading.ac.uk/~jonathan/cdo/) command.
* The forcing filenames are defined by the user. The only requirement is the suffix YYYY.nc, where YYYY are four digits indicating the year of the forcing.

### Parameters
* The main parameter file describe the river network. It must include two variables
*  

