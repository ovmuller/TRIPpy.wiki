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

The entire configuration of a given TRIPpy simulation is provided in the `namelist.input` file. The following table presents a complete list of options for `namelist.input`:

|     Option Name      |     Default Value    | Variable Type |  Description                                                                                                                          |
|----------------------|----------------------|---------------|---------------------------------------------------------------------------|
| <code>forcing_path</code>       | `./data/forcings/`   | character     | Relative or absolute path to the directory with the forcing files |
| `forcing_prefix`     | `total_runoff_flux_` | character     | Prefix of forcing netCDF files.|
| `output_path`        | `./data/output/`     | character     | Relative or absolute path to store the output files. |
| `output_prefix`      | `river_flow_`        | character     | Prefix of output netCDF files of the spinup and the simulation. |
| `params_path`        | `./data/params/'     | character     | Relative or absolute path to the directory with the parameter files.|
| `params_ifile`       | `river_network.nc`   | character     | Filename of the file containing the flow direction and the flow sequence, which defines the river network. |
| `direction_long_name`| `flow_direction`     | character     | Long_name for the netCDF flow direction parameter, part of `params_ifile`.
| `sequence_long_name` | `flow_sequence`      | character     | Long_name for the netCDF flow sequence parameter, part of `params_ifile`.
| `preproc`            | `False`              | boolean       | `True`: The preprocessing will be performed. It means that length, next_x, and next_y will be calculated from the river network. `False`: The preprocessing is omitted. It means that length, next_x, next_y, were already calculated in the file `params_ofile`. Note: The preprocessing sometimes takes longer than the simulation itself. Thus, if it was already calculated for the river network of interest in a previous simulation, omit it by setting this option as `False`. |
| `params_ofile`       | `aux_params.nc`      | character     | Filename of the file containing the auxiliary parameters (length, next_y, and next_x) calculated during the preprocessing. If `preproc = False`, TRIPpy will load the auxiliary parameters from `params_ofile`. |
| `length_long_name`   | `TRIPpy_flow_length` | character     | Long_name for the netCDF flow length parameter, part of `params_ofile`. |
| `next_y_long_name`   | `TRIPpy_next_y`      | character     | Long_name for the netCDF next_y parameter, part of `params_ofile`. |
| `next_x_long_name`   | `TRIPpy_next_x`      | character     | Long_name for the netCDF next_x parameter, part of `params_ofile`. |
| `restart`            | `False`              | boolean       | `True`: The simulation restarts from the time-step set in `restart_t` of the file set in `restart_file`. Check that `spinup_cycles` and `spinup_years` are both set to 0. `False`: The simulation starts from scratch. |
| `restart_file`       | ``                   | character     | Filename of the output file from where the simulation will be restarted.|
| `restart_t`          | `0`                  | integer       | Time-step of the `restart_file` from when the simulation will be restarted. |
| `spinup_years`       | `1`                  | integer       | Number of spinup years per cycle. The corresponding forcing files must be available to run the spinup.|
| `spinup_cycles`      | `1`                  | integer       | Number of spinup cycles. Each cycle runs `spinup_years`. For instance, if spinup_years=2, spinup_cycles=3, and start=2001, the model runs 6 years of spinup sequentially forced by years 2001, 2002, 2001, 2002, 2001, and 2002.|
| `start`              | `2000`               | integer       | Four digits indicating the first year of simulation. It is also used to initiate the spinup, and the restart when `restart = True`. |
| `end`                | `2000`               | integer       | Four digits indicating the last year of simulation.|
| `speed`              | `0.5`                | float         | Flow velocity parameter in [m s<sup>-1</sup>]. It is fix in time and space. |
| `meander`            | `1.4`                | float.        | Meandering ratio parameter [dimensionless]. It should be >= 1. The river length between two connected grid cells is calculated as l=m.d, where m is the meandering ratio, and d is the linear distance between the grid cells. |

# rivers_timestep: Timestep of the simulations. This integer value is multiplied by the timestep of the forcings to get the timestep of the simulation. Currently should be set as 1, thus the simulation timestep adopts the forcing timesteps. In future version is expected to makes it more flexible, for instance, allowing the simulation at monthly time-scale from daily forcings.
# antarctica: [True] when the river network defined in the params_ifile includes Antarctica. This flag is needed given that several checks are needed when the Antarctica is part of the domain given the number of exceptions arise around the latitude -90, in particular, around the South Pole, which has much more than eight neigbours present in any other gridcell.
