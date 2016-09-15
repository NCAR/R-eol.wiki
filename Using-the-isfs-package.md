Here is a basic example of how to install and use the **isfs** package.  This assumes you have downloaded one or more sets of ISFS NetCDF files to sub-directories of _/mydata/VERTEX/netcdf_, and that there is one sub-directory there, called _instrument_.

    install.packages(c("eolts","eolsonde","isfs"),repos="https://www.eol.ucar.edu/software/R")
    library(isfs)
    find_datasets("/mydata/VERTEX","netcdf")
    dataset("instrument")
    dpar(start="2016 sep 15 00:00",lenday=7)
    # fetch wind speed from all 3d sonic anemometers
    x = dat("spd")
    plot(x)
    # compute TKE from specific height on a specific station
    dpar(stns=0,heights=33)
    x = dat("TKE")