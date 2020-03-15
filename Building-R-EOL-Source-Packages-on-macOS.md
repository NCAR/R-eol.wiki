## Xcode
Install Xcode from the "App Store..." under the main Apple menu.

## R and necessary R packages

Install or upgrade to the latest version of R, from https://cran.r-project.org/bin/macosx/.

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

## pdflatex (not critical)

Building PDF documentation, requires the pdflatex command, which is available in BasicTeX.pkg from https://www.tug.org/mactex/.  pdflatex is installed to `/Library/TeX/texbin/pdflatex`.

## Build and Install from a git clone

Clone the R-eol repo and build the packages from source:

    cd somewhere
    git clone http://github.com/NCAR/R-eol.git
    cd R-eol/packages
    ./build.sh -e -i -s

## Build and Install from a source package

Or you can use the **install.packages** function in R.  If there exists a source package with a newer version than the most recent binary package on the EOL R repository, the **install.packages** function in R will ask if you want to build from the source package:

    R --vanilla
    
