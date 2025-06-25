# Installing R-eol packages

## Initial Setup

### Linux

On Linux systems, installing R packages requires compiling C and C++ code from source. In addition you'll need development packages for the following libraries: **fftw**, **netcdf**, **GeographicLib** and **udunits2**.

On RedHat systems use yum, or dnf, to install R and development packages:

    sudo yum groupinstall "Development Tools"
    sudo yum install autoconf automake R netcdf-devel udunits2-devel fftw-devel GeographicLib-devel

On Debian:

    sudo apt-get update
    sudo apt-get install build-essential autoconf automake R netcdf-dev udunits2-dev fftw-dev GeographicLib-dev

If you want the packages to be available to all users on RedHat or Debian, create the site library directory and make it writable by your $USER (or group):

    sudo mkdir -p /usr/local/lib/R/site-library
    sudo chown $USER /usr/local/lib/R/site-library

### macOS

On Macs, the installation of R and R packages may be less prone to permission errors if it is done from an account with administrator privileges.

#### Binary vs Source on Mac

For Macs, binary as well as source versions of R packages are available. The binary packages do not require compiling C/C++ code, and therefore do not require that you install a software development environment on the Mac.  With the R-eol packages some care has been taken to link them to static versions of software development libraries, such as the NetCDF library, so that users should not need other associated development packages, such as NetCDF, on their system. 

If you want to make changes to the R-eol packages, and build and test them on a Mac, then you will need a software development environment.  Also, automated builds of binary packages for Macs is not currently working, and so the binary versions for Mac on the EOL R repository may lag behind the source versions as changes are made.

See [Building-R-EOL-source-packages-on-macOS](Building-R-EOL-Source-Packages-on-macOS) for instructions on installing the C/C++ development environment.

#### Installing

Install R, from https://cran.r-project.org/bin/macosx/. If you plan to use the pre-built R-eol binary packages, install the version of R shown in the path to the PACKAGES file at [macOS binary packages](../../R-eol/wiki#binary-packages-for-macos).

On a Mac, the **install.packages** function will check the versions of the most recent binary and source packages on the EOL repository.  If the source version is more recent than the binary, you will be asked which one you want to install. If you don't need a bleeding-edge feature of the source version, you can install the binary.

#### Optional XQuartz on macOS

If you plan to run R on macOS and display on a Unix system, you should also install XQuartz, which provides the X.Org X Window System for macOS, supporting the **x11** and **tcltk** graphics devices in R.  XQuartz can be downloaded from **https://www.xquartz.org/**, and as recommended on the R download page: "Always re-install XQuartz when upgrading your macOS to a new major version."  

## Install Other R Packages Used by R-eol
    R --vanilla << EOD
    options(repos=c("http://cran.us.r-project.org"))
    install.packages(c("splusTimeDate","gWidgets2","splusTimeSeries", "quantreg", "maps", "Rcpp", "RUnit"))
    EOD

## Installing EOL R packages

The **eolts**, **eolsonde** and **isfs** packages are on the EOL R repository, `https://archive.eol.ucar.edu/software/R`.  They can be installed, as shown below, from the command-line, from the R application on Macs or with RStudio.

### Build and Install source packages on Linux or Mac

    R --vanilla << EOD
    options(repos=c("http://cran.us.r-project.org","https://archive.eol.ucar.edu/software/R"))
    install.packages(c("eolts","eolsonde","isfs"))
    EOD

On a multi-user server system, add a **lib** argument to install the packages for all users, in the site library:

    install.packages(c("eolts","eolsonde","isfs"), lib=.Library.site[1])

### Build and Install binary packages on Mac

To force a binary install on a Mac, add a type="binary" option to **install.packages**:

    R --vanilla << EOD
    options(repos=c("http://cran.us.r-project.org","https://archive.eol.ucar.edu/software/R"))
    install.packages(c("eolts","eolsonde","isfs"), type="binary")
    EOD

### Mac R App

From the Mac R application, under **Packages & Data** -> **Package Installer**, choose **Other Repository**, with a value of __https://archive.eol.ucar.edu/software/R__.  Select **Binary Format Packages** to force a binary install. Then **Get List**, select the  eolts, isfs and eolsonde packages, enable **Install Dependencies** and do **Install Selected**.

### Rstudio
In Rstudio, use the **Tools** -> **Install Packages**, or **Check for Package Updates**.

# Updating

To update CRAN and R-eol packages:

    R --vanilla << EOD
    update.packages(repos="http://cran.us.r-project.org",ask=FALSE)
    update.packages(repos="https://archive.eol.ucar.edu/software/R")
    EOD

If you have updated to a new major version of R, add checkBuilt=TRUE to rebuild all packages for the new version:

    R --vanilla << EOD
    update.packages(repos="http://cran.us.r-project.org",ask=FALSE, checkBuilt=TRUE)
    update.packages(repos="https://archive.eol.ucar.edu/software/R", checkBuilt=TRUE)
    EOD

# Using isfs R package
        
Here is an example of reading and plotting ISFS NetCDF data. This assumes you have downloaded one or more sets of ISFS NetCDF files to sub-directories of _/mydata/VERTEX/netcdf_. Change the arguments to _find_datasets_ to fit your data directory layout. 

The dataset name, _noqc_instrument_ in this example, matches the value of the global attribute _dataset_ in the NetCDF files in a sub-directory. Change the string argument passed to the _dataset_ function to match the name of the dataset you have downloaded.

    library(isfs)
    # display top help page. html pages are much better than plain text
    options(help_type="html")
    ? eolts
    ? isfs
    # search for your datasets
    ds = find_datasets("/mydata/VERTEX","netcdf")
    # show the dataset names
    names(ds)
    # select one
    dataset("noqc_instrument")
    options(time.zone="US/Eastern")
    # Set the start time, and length of time-series to read.
    dpar(start="2016 sep 5 00:00",lenday=7)
    # read horizontal wind speed from all 3D sonic anemometers
    x = dat("spd")
    plot(x)
    # compute TKE from specific heights on a specific station
    dpar(stns=0,hts=c(33,49))
    x = dat("TKE")
    summary(x)
    # exit R
    q()

## Rprofile.site

On EOL systems, an **Rprofile.site** file has been installed to $RHOME/etc (/usr/lib64/R/etc) to setup the environment for ISFS users. This file is in the git repository under the top-level etc directory.

# Geoid Models for GeographicLib and eolsonde

The eolsonde package uses the GeographicLib software to compute altitudes above the geoid.

If you want to use the geoid_height function in eolsonde, you need one or more geoid models, which are available in tar.bz2 files from http://sourceforge.net/projects/geographiclib/files/geoids-distrib/. 

    cd /usr/local/share
    mkdir GeographicLib
    cd GeographicLib
    tar xjf ~/Downloads/egm96-5.tar.bz2
    tar xjf ~/Downloads/egm2008-1.tar.bz2
