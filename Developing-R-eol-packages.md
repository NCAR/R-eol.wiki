## R Documentation
To get up-to-speed on R development, the following are a good place to start:

* https://www.r-project.org/
* https://cran.r-project.org/doc/manuals/r-release/R-exts.pdf
* https://cran.r-project.org/doc/manuals/r-release/R-ints.pdf

## Package Directory Structure
The directories of each of the packages have the following layout:
* R: source code
* src: C and C++ source code
* man: help file documentation
* tests: all .R files in this directory are run by `R CMD check`. For these packages there is only the file `doRUnit.R`, which uses the RUnit package to run tests in `inst/unitTests/runTests.R`.
* inst
  * include: C/C++ header files for linking from other packages, as specified by the `LinkingTo` parameter in the package `DESCRIPTION` file.
  * unitTests: all files of the form `runit*.R` in this directory are run by  `inst/unitTests/runTests.R`.
     * data: data files used in RUnit tests

## Development Cycle
The development cycle typically consists of the following iteration:

1. update code, documentation, build infrastructure
2. `packages/build.sh [-e] [-s] [-i]`
   * -e: build eolts, -s: build eolsonde, -i: build isfs
   * this script places the built packages on **.Library.site[1]** (or for Macs on **.Library[1]**). These variables are set from the environment variables in `$R_HOME/etc/Renviron`. Do: `R --vanilla --slave -e 'cat(.Library.site[1]'` to see the value. On our installations it is typically `/usr/local/lib/R/site-library`. This directory must exist and you must have write permission.  Do `R RHOME` to see the value of `$R_HOME`.
3. fix compile/run errors, repeat
4. run checks and tests: `packages/build.sh -c [-e] [-s] [-i]`
    * -c: run `R CMD check` and its tests on one or more packages
5. if tests fail, the output is not very informative.  You will likely want to run them by hand, as follows, for the **eolts** package in this example:
  * `cd R-eol/packages/eolts/inst`
  * `R`
  * `source("unitTests/runTests.R")`
  * `tests <- runTestSuite(testSuite)`

When your modifications are satisfactory, commit them to the master branch on github.  The jenkins CI server will then pull them from github, build and test them, and, if successful, install them on the EOL R repo, at https://archive.eol.ucar.edu/software/R/src/contrib/PACKAGES.