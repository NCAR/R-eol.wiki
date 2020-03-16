## Install/Update R 

Install or update to the latest version of R, from https://cran.r-project.org/bin/macosx/.

## Install/Update Xcode

Xcode contains the C and C++ development environment for Mac.  It is available from the "App Store..." under the main Apple menu.

## Install/Update XQuartz

XQuartz provides the X.Org X Window System for macOS.  Download it from https://www.xquartz.org/.

As recommended on the R download page: "Always re-install XQuartz when upgrading your macOS to a new major version."  
## Install Necessary R packages

Then, from R, install or update the R packages used by **eolts**, **isfs** and **eolsonde**:

    R --vanilla
    options(repos=c("http://cran.us.r-project.org"))
    install.packages(c("splusTimeDate","gWidgets2","splusTimeSeries", "quantreg", "maps", "Rcpp", "RUnit"))

## Software Development Packages

In order to build the **eolts**, **isfs** and **eolsonde** packages from source on a Mac you need to install some software development packages. **homebrew** is a tool for installing development packages on a Mac.

First install homebrew, see http://brew.sh/index.html.

Then, in a terminal window:

    brew install netcdf
    brew install udunits
    brew install fftw
    brew install geographiclib
    brew install pkg-config
    brew install autoconf
    brew install automake

### Tweak to GeographicLib to Build Static Library

Edit the brew recipe, to add `", -DGEOGRAPHICLIB_LIB_TYPE=BOTH"` to the cmake command:

    brew edit geographiclib

The cmake command should look like:

    system "cmake", "..", "-DCMAKE_OSX_SYSROOT=#{MacOS.sdk_path}", "-DGEOGRAPHICLIB_LIB_TYPE=BOTH", *std_cmake_args

Then rebuild:

    brew reinstall -s geographiclib

## pdflatex (not critical)

Building PDF documentation, requires the pdflatex command, which is available in BasicTeX.pkg from https://www.tug.org/mactex/.  pdflatex is installed to `/Library/TeX/texbin/pdflatex`.

## Build and Install from a source package on the EOL R Repository

If a source package exists on the EOL R repository with a newer version than the most recent macOS binary package, the **install.packages** function will, by default, ask if you want to build from the source package. Or you can add a **type="source"** option to force a build from source:

    R --vanilla
    options(repos=c("http://cran.us.r-project.org","https://archive.eol.ucar.edu/software/R"))
    install.packages(c("eolts","eolsonde","isfs"), type="source")
    
## Build and Install from a git clone

Or you can build from a git clone of R-eol.

    cd somewhere
    git clone http://github.com/NCAR/R-eol.git
    cd R-eol/packages
    ./build.sh -e -i -s

