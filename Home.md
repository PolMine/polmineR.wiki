# Installation
## System requirements
The driller package can be installed on:
- Mac OS
- Unix/Linux Systems

*To explain:* The polmineR is an R-package meant to be portable. However, the rcqp-package, which is the crucial interface to use the Open Corpus Workbench as an interface cannot be installed on Windows systems. Windows users might either set up a dual boot system, or run Linux in a virtual environment. A lightweight Lubuntu with an installation of the PolMine-Toolkit is available with the "PolMine-Distro".

## Dependencies
### R-packages
- rcqp (installation is a bit nasty)
- xlsx
- plyr
- sendmailR

### C libraries

### other requirements
- Java (for R-package xlsx)

## Installation on Linux
If R is not yet installed ... 
```sh
sudo apt-get update
sudo apt-get install r-base
sudo apt-get install texinfo # needed for creating vignettes
sudo apt-get install texlive # needed for creating vignettes
```
Libraries that are needed for installing rcqp - some installations from the command line ...
```sh
sudo apt-get install libglib2.0-dev
sudo apt-get install pkg-config
sudo apt-get install libpcre3 libpcre3-dev
sudo apt-get install libcurl4-openssl-dev
sudo apt-get install byacc
sudo apt-get install flex
sudo apt-get install bison
sudo apt-get -f install # if needed
```
Install Java for (for package xlsx)
```sh
sudo apt-get install openjdk-7-jdk
sudo R CMD javareconf
sudo apt-get install r-cran-rjava

```

Install dependencies of rcqp in R
```R
install.packages(„plyr“)
install.packages(„tm“)
install.packages(„devtools“)
install.packages(„RUNit“)
```
On the command line again ...
```sh
sudo R CMD INSTALL rcqp
```
Now polmineR can be installed. That can be done from R ...
```r
library(„devtools“)
install_github(„ablaette/DataTablesR“)
install_github(„PolMine/polmineR“)
install_github(„PolMine/polmineR.graph“)
install_github(„PolMine/polmineR.shiny“)
```
