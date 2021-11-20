## General R Documentation

* Introduction: https://cran.r-project.org/doc/manuals/r-release/R-intro.pdf
* Installation: https://cran.r-project.org/doc/manuals/r-release/R-admin.pdf
* FAQ: https://cran.r-project.org/doc/manuals/r-release/R-FAQ.pdf

## EOL R Packages

This git repository contains code for the R packages **eolts**, **eolsonde**, and **isfs**. These packages are developed and used for data analysis at the [Earth Observing Laboratory](https://www.eol.ucar.edu/) of the [National Center for Atmospheric Research](https://ncar.ucar.edu/).

* eolts: Support for reading, writing, manipulating and plotting time series, including generation of spectra.
* eolsonde: Support for reading, writing, manipulating and plotting soundings.
* isfs: Manipulations and derivations of meteorological quantities. Used by the NCAR EOL [Integrated Surface Flux System (ISFS)](https://www.eol.ucar.edu/node/152).

## EOL R Repository

The packages are available on the EOL R repository, `https://archive.eol.ucar.edu/software/R`. Source versions of the packages are available for Linux and Mac.  Binary versions are available for Macs and, as requested, for Windows.

To download and install these packages, use the **install.packages()** function in R, as described in [Installing and Using the R-eol packages](Installing-and-Using-the-R-EOL-packages).

Due to security restrictions, a browser cannot list the contents of the EOL R repository but you can view what packages are available, by entering the exact URL of a PACKAGES file, as follows.

### Current Source Packages
Source packages are automatically generated after a commit to the master branch on the github repository, after about an hour.

* http://archive.eol.ucar.edu/software/R/src/contrib/PACKAGES
### Binary Packages for macOS

Currently an automated build of macOS binary packages is not working. Instead, these packages are manually updated, most likely after a significant commit to git.

#### R 4.1
MacOS binary packages, for R version 4.1, have been tested on Big Sur, 11.4 and Monterey, 12.0

* http://archive.eol.ucar.edu/software/R/bin/macosx/contrib/4.1/PACKAGES

#### R 4.0
MacOS binary packages, for R version 4.0, have been tested on Catalina, 10.15.

* http://archive.eol.ucar.edu/software/R/bin/macosx/contrib/4.0/PACKAGES

#### R 3.6
These packages, labeled El Capitan, 10.11, work on macOS versions through Catalina, 10.15, with R 3.6. They have not been updated since the release of R 4.0 for macOS. macOS users should upgrade to R 4.1 to have access to the most recent binary packages.
* http://archive.eol.ucar.edu/software/R/bin/macosx/el-capitan/contrib/3.6/PACKAGES

### Binary Packages for Windows
Windows binary packages have been built at https://win-builder.r-project.org/, and are available on the EOL R repository for R 4.0 and 4.1:

* http://archive.eol.ucar.edu/software/R/bin/windows/contrib/4.0/PACKAGES
* http://archive.eol.ucar.edu/software/R/bin/windows/contrib/4.1/PACKAGES

