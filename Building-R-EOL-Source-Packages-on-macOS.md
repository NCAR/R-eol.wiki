## Xcode
Install Xcode from the "App Store..." under the main Apple menu.

## R and necessary R packages

Install or upgrade to the latest version of R, from https://cran.r-project.org/bin/macosx/.

Then, from the R command line, install or update the R packages used by **eolts**, **isfs** and **eolsonde**:

    R --vanilla
    options(repos=c("http://cran.us.r-project.org"))
    install.packages(c("splusTimeDate","gWidgets2","splusTimeSeries", "quantreg", "maps", "Rcpp", "RUnit"))

## Software Development Packages

In order to build the **eolts**, **isfs** and **eolsonde** packages from source on a Mac you need to install some software development packages. **homebrew** is a tool for installing development packages on a Mac.

First install homebrew, see http://brew.sh/index.html.

Then with homebrew:

    brew install netcdf
    brew install udunits
    brew install fftw
    brew install geographiclib
    brew install pkg-config
    brew install autoconf
    brew install automake

## pdflatex (not critical)

In order to build documentation in PDF form, you need the pdflatex command. That command is available in BasicTeX.pkg from https://www.tug.org/mactex/.  pdflatex is installed to `/Library/TeX/texbin/pdflatex`.

## Download and Build the R-eol packages

Clone the R-eol repo and build the packages from source:

    cd somewhere
    git clone http://github.com/NCAR/R-eol.git
    cd R-eol/packages
    ./build.sh -e -i -s

## R Documentation on Developing Packages

The reference documentation on creating R packages is:
https://cran.r-project.org/doc/manuals/R-exts.html#Creating-R-packages.
