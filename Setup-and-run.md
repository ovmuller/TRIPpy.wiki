## Setup

In order to run TRIPpy, you need to have Anaconda installed on your machine. Anaconda is a popular Python distribution that includes the `conda` command-line tool. Visit the Anaconda website at https://www.anaconda.com/products/individual and download the appropriate version of Anaconda for your operating system (Windows, macOS, or Linux).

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
    │   │   ├── land_mrro_Lmon_HadGEM3-GC31-HM_hist-1950_r1i1p1f1_gn_YYYY.nc
    │   └── regional
    │       └── TRF_monthly_wrf_fcsts_2019.nc
    │── params
    │   ├── global
    │   │   ├── DRT_qd_dir_seq.nc
    │   │   └── DRT_qd_length_next.nc
    │   └── regional
    │       ├── DRT_10th_dir_seq.Parana.nc
    │       └── DRT_10th_length_next.Parana.nc
    └── output
        ├── global
        └── regional
```
`LICENSE` describes the license for the software.<br>
`README.md` provides information about the repository.<br>
`environment.yml` contents information needed to create the python environment called TRIPpy.<br>
`namelist.input` is a configuration file to run the model. Note that it is a symbolic link to `nameless.input.regional`, i.e., you can have multiple configuration files and link to the one you wish to run. <br>
`namelist.input.global` and `namelist.input.regional` are the configuration files for two separate simulations provided as examples. They are further explained below.<br>
`TRIPpy.py` has the entire code of the model.