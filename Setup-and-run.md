## Setup

In order to run TRIPpy, you need to have Anaconda installed on your machine. Anaconda is a popular Python distribution that includes the `conda` command-line tool. Visit the [Anaconda website](https://www.anaconda.com/products/individual) and download the appropriate version of Anaconda for your operating system (Windows, macOS, or Linux). Data files are all in netCDF format. To enhance your workflow when working with TRIPpy files, we recommend using `cdo` (Climate Data Operators), `ncdump`, and `ncview`. While not mandatory, these tools provide valuable functionalities for manipulating, examining, and visualizing netCDF files. Installation instructions for different platforms can be found at the following links: [cdo](https://www.met.reading.ac.uk/~jonathan/cdo/), [ncdump](https://www.unidata.ucar.edu/software/netcdf/docs/netcdf_utilities_guide.html#ncdump), and [ncview](http://meteora.ucsd.edu/~pierce/ncview_home_page.html).

Then, download TRIPpy from [releases](https://github.com/ovmuller/TRIPpy/releases) and complete the setup doing:

```
$ tar xf TRIPpy.X.Y
$ conda env create -f environment.yml
```
The `tar` command extract the files and folders of TRIPpy version X.Y, while the `conda` command creates the python environment with the packages needed to run the model. 

**And that is it! The model is ready to be run.** But, before it, let's have an overview of the provided files and directories.

### TRIPpy structure

The TRIPpy.X.Y directory includes:
```
├── LICENSE
├── README.md
├── environment.yml
├── namelist.input -> namelist.input.regional
├── namelist.input.global
├── namelist.input.regional
├── TRIPpy.py
└── data
    ├── forcings
    │   ├── global
    │   │   └── land_mrro_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_YYYY.nc
    │   └── regional
    │       └── TRF_monthly_wrf_fcsts_2019.nc
    │── params
    │   ├── global
    │   │   └── DRT_qd_dir_seq.nc
    │   └── regional
    │       └── DRT_10th_dir_seq.Parana.nc
    └── output
        ├── global
        └── regional
```
`LICENSE` describes the license for the software.<br>
`README.md` provides information about the repository.<br>
`environment.yml` contents information needed to create the python environment called TRIPpy.<br>
`namelist.input` is a configuration file to run the model. Note that it is a symbolic link to `nameless.input.regional`, i.e., you can have multiple configuration files and link to the one you wish to run. <br>
`namelist.input.global` and `namelist.input.regional` are the configuration files for two separate simulations provided as examples. They are further explained below.<br>
`TRIPpy.py` has the entire code of the model.<br>
Any TRIPpy simulation requires forcing files, parameter files, and generate output files. All these files are in netCDF format. The `data` directory has three directories (`forcings`, `params`, and `output`) that help to organise the simulation. Note that within those directories there are two sub-directories called `global` and `regional` that are used to run the two simulations proposed as examples of TRIPpy. Further detail of these files is given below.

## Running examples
### Regional simulation

This example simulates the Paraná river flow for the year 2019 at 0.1° resolution, forced by total runoff [kg m<sup>2</sup>s<sup>-1</sup>] from the WRF model. 
To run the simulation execute:
```
$ conda activate TRIPpy
$ ln -s namelist.input.regional namelist.input
$ python3 TRIPpy.py
```

The `conda` command activates the environment with the python packages needed by the model.<br>
The `namelist.input` is the file used by TRIPpy to read the configuration of the simulation. The `ln` command creates a symbolic link of `namelist.input.regional`, thus `namelist.input` adopts the configuration specified for the regional simulation.<br>
The `python3` command executes the simulation and displays information of the simulation on the screen.<br>

If there are not error messages **congratulations! You have run your first TRIPpy simulation.** Check the output files in `./data/output/regional/`.<br>

### Global simulation

This example simulates the flow of all rivers in the world (except in Antarctica) for the period 2001-2010 at 0.25° resolution, forced by total runoff [kg m<sup>2</sup>s<sup>-1</sup>] from the HadGEM3-GC31-HM-hist-1950_r1i1p1f1 simulation produced by the HadGEM3-GC31 GCM in the framework of the HighResMIP-CMIP6.
 
To run the simulation execute:
```
$ conda activate TRIPpy
$ ln -s namelist.input.global namelist.input
$ python3 TRIPpy.py
```

The `conda` command activates the environment with the python packages needed by the model.<br>
The `namelist.input` is the file used by TRIPpy to read the configuration of the simulation. The `ln` command creates a symbolic link of `namelist.input.global`, thus `namelist.input` adopts the configuration specified for the global simulation.<br>
The `python3` command executes the simulation and displays information of the simulation on the screen.<br>

If there are not error messages **congratulations! You have run your first TRIPpy simulation.** Check the output files in `./data/output/global/`.<br>

## Model workflow

