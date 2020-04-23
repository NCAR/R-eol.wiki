## R Documentation
Documentation on R package development can be found at:

* https://www.r-project.org/
* building packages: https://cran.r-project.org/doc/manuals/r-release/R-exts.pdf
* C/C++ interface (advanced): https://cran.r-project.org/doc/manuals/r-release/R-ints.pdf

## Source Directory Structure
A git clone of R-eol will have the following layout:
* `packages`
  * `build.sh`: script to build, install and test packages
  * `eolts`, `isfs`, `eolsonde`
    * `R`: source code
    * `src`: C and C++ source code
    * `man`: help file documentation
    * `tests`: all .R files in this directory are run by `R CMD check`. For these packages there is only the file `doRUnit.R`, which uses the RUnit package to run tests in `inst/unitTests/runTests.R`.
    * `inst`: the contents of this directory are installed with the package.
      * `include`: C/C++ header files for linking from other packages, as specified by the `LinkingTo` parameter in a package `DESCRIPTION` file.
      * `unitTests`: all files of the form `runit*.R` in this directory are run by  `inst/unitTests/runTests.R`.
          * `data`: data files used in RUnit tests
* `scripts`: scripts used by jenkins CI server
## Build Script
`build.sh` has the following options:

 * `-e`: build eolts
 * `-s`: build eolsonde
 * `-i`: build isfs
 * `-c`: check and test packages, including the `unitTests`.
 * `-t`: run only the `unitTests` for a package, rather than a full check.

For each package, specified with -e, -s or -i, `build.sh`:

1. Runs `git describe` to determine the version number of the package
1. Writes the version to the `DESCRIPTION` file for the package
1. Runs `autoreconf` to generate `configure` from `configure.ac`.
1. Does `R CMD build` to create the package source tar.gz file
1. Does `R CMD INSTALL -l $rlib` to compile the source and install the package to `$rlib`. See below.
1. With `-c`, runs `R CMD check` on the source tar file, which compiles it (again) and runs the complete suite of R checks and tests, including the `unitTests`.
1. With `-t`, runs the `unitTests`, via the `runTests("packagename")` function.

### Package Installation

On Linux, the value of the `$rlib` shell variable in `build.sh` is the first site library, as specified by `R_LIBS_SITE` in `$(R RHOME)/etc/Renviron`:

    grep SITE $(R RHOME)/etc/Renviron

and is typically:

    /usr/local/lib/R/site-library

On macOS, `$rlib` is the main R library, `$(R RHOME)/library`, which on a default installation, is:

    /Library/Frameworks/R.framework/Resources/library

Within R, the libraries are contained in the following variables:

    .Library.site[1]
    .Library[1]

The package installation directory must exist and you must have write permission.

## Development Cycle
A development cycle typically consists of the following:

1. `cd packages`
1. Update code, documentation, or the build infrastructure.
1. Run `./build.sh` passing one or more -e, -s or -i options.
1. Fix build and compile errors, repeat.
1. Run checks and tests, adding -c or -t options to -e, -s or -i.

When your modifications are satisfactory, commit them to the master branch on github.  The jenkins CI server will then pull them from github, build and test them, and, if successful, install them on the EOL R repo, at https://archive.eol.ucar.edu/software/R/src/contrib/PACKAGES.

### Running and Developing Tests

The unit tests consist of all functions with names starting with `test`, in files of the form `runit*.R`, in the directories `packages/*/inst/unitTests` where `*` is the package name: eolts, isfs or eolsonde.

In addition to using the `-c` or `-t` options to `build.sh`, the tests can also be run interactively from an installed package:

    runTests("eolts")      # or "isfs" or "eolsonde"
    tests <- runTestSuite(testSuite)
    
For an installed package, the `runit*.R` files are found in the `unitTests` directory, at `$lib/*/unitTests`, where $lib is where the packages are installed, either `.Library.site[1]` or `.Library[1]`, as discussed above.

### Debugging the configure step

If you get errors when installing a package from source form, such as a header file or library not found, or claiming that the compiler can't create executables, then run autoreconf and ./configure by hand, and look at config.log. For example: 

    cd R-eol/packages/eolts
    autoreconf
    ./configure
    more config.log

If there are errors in building a package on the CRAN repository, then download the tar file by hand, unpack it and run configure:

    tar xzf RNetCDF_1.2-1.tar.gz
    cd RNetCDF
    LIBS="-lhdf5 -lhdf5_hl" ./configure  # example of changing LIBS
    more config.log
