## 3.1 TRIPpy workflow

As indicated in the [examples](https://github.com/ovmuller/TRIPpy/wiki/2.-Setup-and-run-examples#22-running-examples), `python TRIPpy.py` executes the simulation following the configuration set in `namelist.input`. Although it is not mandatory, the simulation files are typically organised in three directories: 
```
└── data
    ├── forcings
    ├── params
    └── output
``` 
If your experiment includes more than one simulation, it is recommended to create subdirectories, within the three directories, named with something referring to each simulation. For instance, in the provided [examples](https://github.com/ovmuller/TRIPpy/wiki/2.-Setup-and-run-examples#22-running-examples) we created subdirectories called `regional` and `global`.

The key steps of the model code when a simulation is carried out are:
1. It reads the configuration from the `namelist.input` file, and writes the `namelist.output` in the `output` directory. `namelist.ouput` includes all the configuration variables defined in `namelist.input` along with those variables that adopt default values as they were not defined (if any).
2. It loads the river network and related parameters from the `params` directory. If preprocessing is activated (`preproc = True`) in `namelist.input`, then the related parameters are calculated and stored in the same directory. The preprocessing usually takes longer than the simulation itself. If you plan to run more simulations using the same river network, you can deactivate it (`preproc = False`) and the model will load the river network related parameters from `params_ofile`.
3. It runs the spinup. The rivers are initially empty (no flow). To generate a reasonable initial state of river flow, it is recommended to run at least one year of spinup. It is done by setting `spinup_years`>0 and `spinup_cycles`>0. To run the spinup, the model loads forcing files from the `forcings` directory and simulates the river flow. The spinup outputs are stored in the `output` directory.  
4. It runs the simulation. The model loads forcing files from the `forcings` directory and simulates the river flow. The spinup outputs are stored in the `output` directory. 

The key part of the configuration and basic information about the outputs are displayed on the screen.

## 3.2 Output grid
Forcings and parameters do not necessarily share the same grid. The output files adopt the grid of the river network. In steps (3) and (4) of the model workflow, the forcings are regridded to the parameters grid by applying the nearest-neighbour interpolation. The next figure shows how the domain and grid vary between the forcings, the parameters, and the output files.

![image](https://github.com/ovmuller/TRIPpy/assets/52465917/4da95ba8-b727-471d-9b20-82d680bc24a4)
*Domain and grid of: forcings (left), parameters (center), and outputs (right).*

## 3.3 IO files
For gridded data (forcings, parameters, and outputs), NetCDF is the only supported format.

### Forcings
* The forcing files must include a variable named `runoff_flux` expressed in [kg m<sup>2</sup> s<sup>-1</sup>] with latitude, longitude, and time as varying dimensions. 
* TRIPpy is ready to load one file per year of simulation. If you have daily or monthly forcings, aggregate them on annual basis using [cdo](https://www.met.reading.ac.uk/~jonathan/cdo/) command.
* The forcing filenames are defined by the user. The only requirement is the suffix YYYY.nc, where YYYY are four digits indicating the year of the forcing.

### Parameters
* The main parameter file describe the river network. It must include two variables named by default as `flow_direction` and `flow_sequence`, although the user may use different names for that variables. Similarly, the filename is defined by the user. Their varying dimensions are latitude (from south to north) and longitude (from west to east).
* Flow direction is an integer in the range [0-12], which defines the direction of the flow for each grid cell. Zero (0) is used for grid cells in the ocean or those where the simulation is not wanted (e.g., outside a delimited basin as in the provided [regional example](https://github.com/ovmuller/TRIPpy/wiki/2.-Setup-and-run-examples#regional-simulation). One (1) indicates flow to the north, two (2) to the northeast, ..., and eight (8) to the northwest. Nine (9) indicates exhoreic outlet. Twelve (12) indicates endhoreic outlet. Ten and eleven (10, 11) are not used. See schematic example figure below.
* Flow sequence is an integer label that indicates the hierarchy of the grid cell in the river catchment, being 1 for grid cells that do not receive input from neighbors and maximum (in the catchment) at river mouth (see schematic example figure below). It is a parameter that can be estimated from the flow direction. In future TRIPpy releases it is expected to provide functions to calculate it within the model preprocessing. 
* A second file with parameters is generated during the preprocessing. This file includes the variables named `length`, `next_y`, and `next_x`. The former is the river length [m] between two connected grid cells, while `next_y` and `next_x` indicates the (y,x) location of the next downstream point.
 
![image](https://github.com/ovmuller/TRIPpy/assets/52465917/5b1e13e6-2051-4033-8b97-2ca07ce8a3cf)<br>
*Schematic example of flow direction and flow sequence parameters.*

### Outputs
* In all simulations the first output is the `namelist.output`, which basically log the configuration of the simulation. It basically takes the configuration set in `namelist.input` and completes it with default values when there are omitted variables in `namelist.input`.  
* The spinup and simulation output files are store by time-step. These files include two variables named `outflow` [kg s<sup>-1</sup>], and `storage` [kg].
* The spinup and simulation outputs get the grid and domain from the parameters (see previous figure). Note that grid cells with flow direction set to zero get missing value in the output files. 
* The spinup output filenames start with the prefix set by the user, completed with 'spincycleX_spinyearY_tZZZ.nc', where X is the spinup cycle number starting from 0, Y is the spinup year number starting from 0, and ZZZ is the timestep starting from 0. 
* The simulation output filenames start with the prefix set by the user, completed with 'YYYY_tZZZ.nc', where YYYY is the simulated year expressed with four digits, and ZZZ is the timestep starting from 0 for each year. 

## 3.4 Configuration

The entire configuration of a given TRIPpy simulation is provided in `namelist.input`, which can be either a file or a soft link to another file as shown in the [examples](https://github.com/ovmuller/TRIPpy/wiki/2.-Setup-and-run-examples#22-running-examples). The following table presents a complete list of options in `namelist.input`:

|     Option Name      |     Default Value    | Variable Type |  Description                                                                                                                          |
|----------------------|----------------------|---------------|---------------------------------------------------------------------------|
| <samp>forcing_path</samp>       | <samp>'./data/forcings/'</samp>   | character     | Relative or absolute path to the directory with the forcing files |
| <samp>forcing_prefix</samp>     | <samp>'total_runoff_flux_'</samp> | character     | Prefix of forcing netCDF files.|
| <samp>output_path</samp>        | <samp>'./data/output/'</samp>     | character     | Relative or absolute path to store the output files. |
| <samp>output_prefix</samp>      | <samp>'river_flow_'</samp>        | character     | Prefix of output netCDF files of the spinup and the simulation. |
| <samp>params_path</samp>        | <samp>'./data/params/'</samp>     | character     | Relative or absolute path to the directory with the parameter files.|
| <samp>params_ifile</samp>       | <samp>'river_network.nc'</samp>   | character     | Filename of the file containing the flow direction and the flow sequence, which defines the river network. |
| <samp>preproc</samp>            | <samp>False</samp>              | boolean       | <samp>True</samp>: The preprocessing will be performed. It means that <samp>length</samp>, <samp>next_x</samp>, and <samp>next_y</samp> will be calculated from the river network.<br><samp>False</samp>: The preprocessing is omitted. It means that <samp>length</samp>, <samp>next_x</samp>, <samp>next_y</samp>, were already calculated in the file <samp>params_ofile</samp>. Note: The preprocessing sometimes takes longer than the simulation itself. Thus, if it was already calculated for the river network of interest in a previous simulation, omit it by setting this option as <samp>False</samp>. |
| <samp>params_ofile</samp>       | <samp>'aux_params.nc'</samp>      | character     | Filename of the file containing the auxiliary parameters (length, next_y, and next_x) calculated during the preprocessing. If <samp>preproc = False</samp>, TRIPpy will load the auxiliary parameters from <samp>params_ofile</samp>. |
| <samp>restart</samp>            | <samp>False</samp>              | boolean       | <samp>True</samp>: The simulation restarts from the the last time-step set of the file set in <samp>restart_file</samp>. Check that <samp>spinup_cycles</samp> and <samp>spinup_years</samp> are both set to 0.<br><samp>False</samp>: The simulation starts from scratch. |
| <samp>restart_file</samp>       | <samp>''</samp>                 | character     | Filename of the output file from where the simulation will be restarted. The <samp>start</samp> year of the simulation should be set to the year of the restart file, except when the restart file corresponds to the last time-step of the year. In such case <samp>start</samp> yeas should be set to the next year.|
| <samp>spinup_years</samp>       | <samp>1</samp>                  | integer       | Number of spinup years per cycle. The corresponding forcing files must be available to run the spinup.|
| <samp>spinup_cycles</samp>      | <samp>1</samp>                  | integer       | Number of spinup cycles. Each cycle runs <samp>spinup_years</samp>. For instance, if spinup_years=2, spinup_cycles=3, and start=2001, the model runs 6 years of spinup sequentially forced by years 2001, 2002, 2001, 2002, 2001, and 2002.|
| <samp>start</samp>              | <samp>2000</samp>               | integer       | Four digits indicating the first year of simulation. It is also used to initiate the spinup, and the restart when <samp>restart = True</samp>  |
| <samp>end</samp>                | <samp>2000</samp>               | integer       | Four digits indicating the last year of simulation.|
| <samp>speed</samp>              | <samp>0.5</samp>                | float         | Flow velocity parameter in [m s<sup>-1</sup>]. It is fix in time and space. |
| <samp>meander</samp>            | <samp>1.4</samp>                | float         | Meandering ratio parameter [dimensionless]. It should be >= 1. The river length between two connected grid cells is calculated as l=m.d, where m is the meandering ratio, and d is the linear distance between the grid cells. |
| <samp>antarctica</samp>         | <samp>True</samp>               | boolean       | <samp>True</samp>: The model enables several checks needed to keep the domain circular when the river network defined in the <samp>params_ifile</samp> includes Antarctica. For instance, the South Pole has more than eight neighbours, thus, extra technical considerations are needed to consistently transport the runoff around the Pole.<br><samp>False</samp>: The model disables the extra checks needed when Antarctica is part of the simulation domain.
  
## 3.5 Run your own simulation

The basic steps to run your own simulations are:
1. Prepare the forcing files as indicated in [Forcings](https://github.com/ovmuller/TRIPpy/wiki/3.-IO-and-configuration#forcings).
2. Prepare the river network as indicated in [Parameters](https://github.com/ovmuller/TRIPpy/wiki/3.-IO-and-configuration#parameters).
3. Set the configuration in the `namelist.input` as indicated in [Configuration](https://github.com/ovmuller/TRIPpy/wiki/3.-IO-and-configuration#34-configuration).
4. Run doing:
```
$ conda activate TRIPpy
$ python3 TRIPpy.py 
```
5. Check the outputs in the output directory.

And that's it!!!