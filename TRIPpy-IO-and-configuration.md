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

## IO files
For gridded data (forcings, parameters, and outputs), NetCDF is the only supported format.

### Forcings
* The forcing files must include a variable named `runoff_flux` expressed in [kg m<sup>2</sup> s<sup>-1</sup>] with latitude, longitude, and time as varying dimensions. 
* TRIPpy is ready to load one file per year of simulation. If you have daily or monthly forcings, aggregate them on annual basis using [cdo](https://www.met.reading.ac.uk/~jonathan/cdo/) command.
* The forcing filenames are defined by the user. The only requirement is the suffix YYYY.nc, where YYYY are four digits indicating the year of the forcing.

### Parameters
* The main parameter file describe the river network. It must include two variables named by default as `flow_direction` and `flow_sequence`, although the user may use different names for that variables. Similarly, the filename is defined by the user. Their varying dimensions are latitude (from south to north) and longitude (from west to east).
* Flow direction is an integer in the range [0-12], which defines the direction of the flow for each grid cell. Zero (0) is used for grid cells in the ocean or those where the simulation is not wanted (e.g., outside a delimited basin as in the provided regional example). One (1) indicates flow to the north, two (2) to the northeast, ..., and eight (8) to the northwest. Nine (9) indicates exhoreic outlet. Twelve (12) indicates endhoreic outlet. Ten and eleven (10, 11) are not used. See schematic example figure below.
* Flow sequence is an integer label that indicates the hierarchy of the grid cell in the river catchment, being 1 for grid cells that do not receive input from neighbors and maximum (in the catchment) at river mouth (see schematic example figure below). It is a parameter that can be estimated from the flow direction. In future TRIPpy releases it is expected to provide functions to calculate it within the model preprocessing. 
* A second file with parameters is generated during the preprocessing. This file includes the variables named `length`, `next_y`, and `next_x`. The former is the river length [m] between two connected grid cells, while `next_y` and `next_x` indicates the (y,x) location of the next downstream point.
 
![image](https://github.com/ovmuller/TRIPpy/assets/52465917/5b1e13e6-2051-4033-8b97-2ca07ce8a3cf)<br>
*Schematic example of flow direction and flow sequence parameters.*

### Outputs
* In all simulations the first output is the `namelist.output`, which basically log the configuration of the simulation. It basically takes the configuration set in `namelist.input` and completes it with default values when there are omitted variables in `namelist.input`.  
* The spinup and simulation output files are store by time-step. These files include two variables named `outflow` [kg s<sup>-1</sup>], and `storage` [kg].
* The spinup output filenames start with the prefix set by the user, completed with 'spincycleX_spinyearY_tZZZ.nc', where X is the spinup cycle number starting from 0, Y is the spinup year number starting from 0, and ZZZ is the timestep starting from 0. 
* The simulation output filenames start with the prefix set by the user, completed with 'YYYY_tZZZ.nc', where YYYY is the simulated year expressed with four digits, and ZZZ is the timestep starting from 0 for each year. 

## Configuration
