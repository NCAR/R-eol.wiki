Here is a basic example of how to install and use the **isfs** R package on a Linux or Mac system, to read and analyse ISFS data in NetCDF form.

# Installing isfs R package

## Required Linux Software Development Packages

On Linux systems, installing the R packages requires compiling C and C++ code from source form. In addition you'll need development packages for the following libraries: **fftw**, **netcdf**, **GeographicLib** and **udunits2**.

On RedHat systems:

    sudo yum groupinstall "Development Tools"
    sudo yum install R netcdf-devel udunits2-devel fftw-devel GeographicLib-devel

On Debian:

    sudo apt-get update
    sudo apt-get install build-essential R netcdf-dev udunits2-dev fftw-dev GeographicLib-dev

If you want the packages to be available to all users on RedHat or Debian, create the site library directory and make it writable by $USER:

    sudo mkdir -p /usr/local/lib/R/site-library
    sudo chown $USER /usr/local/lib/R/site-library

## MacOS Development Packages
R packages in static binary form are provided for Macs, which do not need C++ compilation. Therefore no extra software, other than R, should be necessary on a Mac.
 
## Installing EOL R packages

Install the **eolts**, **eolsonde** and **isfs** R packages, from the EOL R repository, **https://archive.eol.ucar.edu/software/R**.  This can be done from the command-line, from the R application on Macs or with RStudio.

From the R command line on Linux or Mac:

    options(repos=c("http://cran.us.r-project.org","https://archive.eol.ucar.edu/software/R"))
    install.packages(c("eolts","eolsonde","isfs"))

To install the packages for all users, in the site library:

    install.packages(c("eolts","eolsonde","isfs"), lib=.Library.site[1])

From the Mac R application, under **Packages & Data** -> **Package Installer**, choose **Other Repository**, with a value of __https://archive.eol.ucar.edu/software/R__.  Choose **Binary Format Packages** and press **Get List**.  Select the eolsonde, eolts and isfs packages, enable **Install Dependencies** and do **Install Selected**.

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

The EOL R packages are frequently updated. To update these packages on your system from the command line:

    R --vanilla
    update.packages(repos="https://archive.eol.ucar.edu/software/R")



