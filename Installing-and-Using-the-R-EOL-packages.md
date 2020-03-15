
# Installing R-eol packages

## Required Linux Software Development Packages

On Linux systems, installing the R packages requires compiling C and C++ code from source form. In addition you'll need development packages for the following libraries: **fftw**, **netcdf**, **GeographicLib** and **udunits2**.

On RedHat systems:

On Fedora, substitute "dnf" for "yum", below.

    sudo yum groupinstall "Development Tools"
    sudo yum install R netcdf-devel udunits2-devel fftw-devel GeographicLib-devel

On Debian:

    sudo apt-get update
    sudo apt-get install build-essential R netcdf-dev udunits2-dev fftw-dev GeographicLib-dev

If you want the packages to be available to all users on RedHat or Debian, create the site library directory and make it writable by $USER:

    sudo mkdir -p /usr/local/lib/R/site-library
    sudo chown $USER /usr/local/lib/R/site-library

## Installing EOL R packages

Install the **eolts**, **eolsonde** and **isfs** R packages, from the EOL R repository, **https://archive.eol.ucar.edu/software/R**.  This can be done from the command-line, from the R application on Macs or with RStudio.

### Binary Packages on macOS

Up-to-date binary R packages for macOS _may_ be available on the EOL R repository. These are binary packages which don't need C++ compilation. Some care has been taken to link them to static versions of software development libraries, such as the NetCDF library, so that users should not need to maintain a C++ development environment on their system.

Therefore, it should be easiest to install the R-eol packagesin binary form on a Mac shown in [Mac binary packages](#build-and-install-binary-packages-on-mac). If that fails you will have to build them from source. See [Building-R-EOL-source-packages-on-MacOSX](Building-R-EOL-Source-Packages-on-macOS)

Currently a static library for GeographicLib is not available for macOS.  Therefore, the GeograpicLib software development package may be needed on your system, if you want to use the **eolsonde** R package.
 
### Build and Install source packages on Linux or Mac

    R --vanilla
    options(repos=c("http://cran.us.r-project.org","https://archive.eol.ucar.edu/software/R"))
    install.packages(c("eolts","eolsonde","isfs"))

On a multi-user server system, install the packages for all users, in the site library:

    install.packages(c("eolts","eolsonde","isfs"), lib=.Library.site[1])

### Build and Install binary packages on Mac

If there is a newer version of a source package on the EOL R repository than the most recent binary package, **install.packages** will ask if you want to upload, build and install the source package.  To force a binary install on a Mac, enter "no" or add a type="binary" option to **install.packages**:

    install.packages(c("eolts","eolsonde","isfs"), type="binary")

### Mac R App

From the Mac R application, under **Packages & Data** -> **Package Installer**, choose **Other Repository**, with a value of __https://archive.eol.ucar.edu/software/R__.  Choose **Binary Format Packages** and press **Get List**.  Select the eolsonde, eolts and isfs packages, enable **Install Dependencies** and do **Install Selected**.

### Rstudio
In Rstudio, use the **Tools** -> **Install Packages**, or **Check for Package Updates**.

# Using isfs R package
        
Here is an example of reading and plotting ISFS NetCDF data. This assumes you have downloaded one or more sets of ISFS NetCDF files to sub-directories of _/mydata/VERTEX/netcdf_. Change the arguments to _find_datasets_ to fit your data directory layout. 

The dataset name, _noqc_instrument_ in this example, matches the value of the global attribute _dataset_ in the NetCDF files in a sub-directory. Change the string argument passed to the _dataset_ function to match the name of the dataset you have downloaded.

    library(isfs)
    # display top help page. html pages are much better than plain text
    options(help_type="html")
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

# Updating

To update the R-eol packages on your system:

    R --vanilla
    update.packages(repos="https://archive.eol.ucar.edu/software/R")

# Geoid Models for GeographicLib and eolsonde

The eolsonde package uses the GeographicLib software to compute altitudes above the geoid.

If you want to use the geoid_height function in eolsonde, you need one or more geoid models, which are available in tar.bz2 files from http://sourceforge.net/projects/geographiclib/files/geoids-distrib/. 

    cd /usr/local/share
    mkdir GeographicLib
    cd GeographicLib
    tar xjf ~/Downloads/egm96-5.tar.bz2
    tar xjf ~/Downloads/egm2008-1.tar.bz2

