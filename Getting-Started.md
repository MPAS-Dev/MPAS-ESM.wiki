This page will help users set up and run a basic test case using the MPAS-ESM application.

## 1. Download the Model Source Code

### Check Git Configuration

Check that git is installed on your machine and that you can reach GitHub. See [Set Up Git](https://help.github.com/articles/set-up-git/) and [Getting Started with GitHub](https://github.com/ufs-community/ufs/wiki/Getting-Started-with-GitHub) for more details.

### Where to Download/Install

All files need to be visible to the compute nodes on your machine. Please go to the appropriate working directory such as `/glade/derecho/scratch/$USER` or `/glade/work/$USER` on NCAR's Derecho HPC platform.

```
cd </path/to/working_directory>
```

where `</path/to/working_directory>` is the path to the directory where you want to place your MPAS-ESM source code.

### Clone the MPAS-ESM Repository

The application source code is hosted on the [MPAS-ESM](https://github.com/MPAS-Dev/MPAS-ESM) repository on GitHub. The following command can be used to clone the [MPAS-ESM](https://github.com/MPAS-Dev/MPAS-ESM) repository:

```
git clone --recursive https://github.com/MPAS-Dev/MPAS-ESM
cd MPAS-ESM
```

## 2. Build Model

The simple `MPAS-DOCN` configuration can be built using following command:

```
./build.sh --component-list=docn --remove --verbose
```

In this case, data ocean (DOCN) capability is provided by Community Data Models for Earth Prediction Systems ([CDEPS](https://github.com/ESCOMP/CDEPS)) and detailed documentation about the CDEPS can be found in [here](https://escomp.github.io/CDEPS/versions/master/html/index.html).

To use active ocean model component `MPAS-MOM6` configuration can be built using following commands:

### Global ###

```
./build.sh --compiler=intel --component-list=mom6,cmeps --remove --verbose
```

### Regional ###

```
./build.sh --compiler=intel --component-list=mom6,cmeps --remove --verbose --regional --install-dir=$PWD/install_regional
```

This will build MOM6 with `dynamic_symmetric` and also enable CDEPS inline capability under CMEPS to fill unmapped regions.


