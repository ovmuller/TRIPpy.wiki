## 2.1 Setup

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
    ├── params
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

## 2.2 Examples for running
### Regional simulation

This example simulates the Paraná river flow for the year 2019 at 0.1° resolution, forced by total runoff [kg m<sup>2</sup> s<sup>-1</sup>] from the WRF model. 
To run the simulation execute:
```
$ conda activate TRIPpy
$ ln -s namelist.input.regional namelist.input
$ python3 TRIPpy.py
```

The `conda` command activates the environment with the python packages needed by the model.<br>
The `namelist.input` is the file used by TRIPpy to read the configuration of the simulation. The `ln` command creates a symbolic link of `namelist.input.regional`, thus `namelist.input` adopts the configuration specified for the regional simulation.<br>
The `python3` command executes the simulation and displays information the following information on the screen.<br>

```

-------------------
Running TRIPpy v1.0
-------------------

Reading namelist.input
Writing namelist.output.TRIPpy_v1.0 to the output directory

Forcing path: ./data/forcings/regional/
Parameters path: ./data/params/regional/
Output path: ./data/output/regional/
Spinup: 1 cycles of 1 years
Period: 2019 - 2019 
Restart: False

Preprocessing parameters for TRIPpy
100%|█████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 210/210 [03:37<00:00,  1.03s/it]
Storing ./data/params/regional/DRT_10th_length_next.Parana.nc

Timestep: 1019520.0 min

Running spinup  1/1
Loading TRF_monthly_wrf_fcsts_2019.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_spincycle0_spinyear0_t000.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_spincycle0_spinyear0_t001.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_spincycle0_spinyear0_t002.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_spincycle0_spinyear0_t003.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_spincycle0_spinyear0_t004.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_spincycle0_spinyear0_t005.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_spincycle0_spinyear0_t006.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_spincycle0_spinyear0_t007.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_spincycle0_spinyear0_t008.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_spincycle0_spinyear0_t009.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_spincycle0_spinyear0_t010.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_spincycle0_spinyear0_t011.nc
Running year 2019
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_2019_t000.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_2019_t001.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_2019_t002.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_2019_t003.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_2019_t004.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_2019_t005.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_2019_t006.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_2019_t007.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_2019_t008.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_2019_t009.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_2019_t010.nc
Storing ./data/output/regional/rivers_wrf_fcsts_Parana_2019_t011.nc
--- 3.7151262879371645 minutes ---
```

If there are not error messages **congratulations! You have run your first TRIPpy regional simulation.** Check the output files in `./data/output/regional/`.<br>

### Global simulation

This example simulates the flow of all rivers in the world (except in Antarctica) for the period 2001-2010 at 0.25° resolution, forced by total runoff [kg m<sup>2</sup> s<sup>-1</sup>] from the HadGEM3-GC31-HM-hist-1950_r1i1p1f1 simulation produced by the HadGEM3-GC31 GCM in the framework of the HighResMIP-CMIP6.
 
To run the simulation execute:
```
$ conda activate TRIPpy
$ ln -s namelist.input.global namelist.input
$ python3 TRIPpy.py
```

The `conda` command activates the environment with the python packages needed by the model.<br>
The `namelist.input` is the file used by TRIPpy to read the configuration of the simulation. The `ln` command creates a symbolic link of `namelist.input.global`, thus `namelist.input` adopts the configuration specified for the global simulation.<br>
The `python3` command executes the simulation and displays the following information on the screen:<br>

```

-------------------
Running TRIPpy v1.0
-------------------

Reading namelist.input
Writing namelist.output.TRIPpy_v1.0 to the output directory

Forcing path: ./data/forcings/global/
Parameters path: ./data/params/global/
Output path: ./data/output/global/
Spinup: 2 cycles of 3 years
Period: 2001 - 2010 
Restart: False

Preprocessing parameters for TRIPpy
100%|█████████████████████████████████████████████████████████████| 584/584 [2:06:16<00:00, 12.97s/it]
Storing ./data/params/global/DRT_qd_length_next.nc

Timestep: 43200.0 min

Running spinup  1/6
Loading land_mrro_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear0_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear0_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear0_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear0_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear0_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear0_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear0_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear0_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear0_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear0_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear0_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear0_t011.nc
Running spinup  2/6
Loading land_mrro_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear1_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear1_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear1_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear1_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear1_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear1_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear1_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear1_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear1_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear1_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear1_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear1_t011.nc
Running spinup  3/6
Loading land_mrro_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear2_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear2_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear2_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear2_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear2_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear2_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear2_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear2_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear2_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear2_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear2_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle0_spinyear2_t011.nc
Running spinup  4/6
Loading land_mrro_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear0_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear0_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear0_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear0_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear0_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear0_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear0_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear0_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear0_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear0_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear0_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear0_t011.nc
Running spinup  5/6
Loading land_mrro_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear1_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear1_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear1_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear1_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear1_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear1_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear1_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear1_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear1_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear1_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear1_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear1_t011.nc
Running spinup  6/6
Loading land_mrro_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear2_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear2_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear2_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear2_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear2_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear2_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear2_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear2_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear2_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear2_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear2_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_spincycle1_spinyear2_t011.nc
Running year 2001
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2001_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2001_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2001_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2001_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2001_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2001_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2001_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2001_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2001_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2001_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2001_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2001_t011.nc
Running year 2002
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2002_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2002_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2002_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2002_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2002_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2002_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2002_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2002_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2002_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2002_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2002_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2002_t011.nc
Running year 2003
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2003_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2003_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2003_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2003_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2003_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2003_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2003_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2003_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2003_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2003_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2003_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2003_t011.nc
Running year 2004
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2004_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2004_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2004_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2004_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2004_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2004_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2004_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2004_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2004_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2004_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2004_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2004_t011.nc
Running year 2005
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2005_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2005_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2005_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2005_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2005_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2005_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2005_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2005_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2005_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2005_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2005_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2005_t011.nc
Running year 2006
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2006_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2006_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2006_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2006_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2006_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2006_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2006_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2006_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2006_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2006_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2006_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2006_t011.nc
Running year 2007
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2007_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2007_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2007_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2007_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2007_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2007_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2007_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2007_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2007_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2007_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2007_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2007_t011.nc
Running year 2008
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2008_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2008_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2008_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2008_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2008_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2008_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2008_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2008_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2008_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2008_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2008_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2008_t011.nc
Running year 2009
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2009_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2009_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2009_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2009_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2009_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2009_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2009_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2009_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2009_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2009_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2009_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2009_t011.nc
Running year 2010
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2010_t000.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2010_t001.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2010_t002.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2010_t003.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2010_t004.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2010_t005.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2010_t006.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2010_t007.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2010_t008.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2010_t009.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2010_t010.nc
Storing ./data/output/global/rivers_qd_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_2010_t011.nc
--- 130.82960076729458 minutes ---
```

If there are not error messages **congratulations! You have run your first global TRIPpy simulation.** Check the output files in `./data/output/global/`.<br>
