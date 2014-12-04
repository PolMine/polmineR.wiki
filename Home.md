# Installation
## System requirements
The driller package can be installed on:
- Mac OS
- Unix/Linux Systems

*To explain:* The driller is an R-package meant to be portable. However, the rcqp-package, which is the crucial interface to use the Open Corpus Workbench as an interface cannot be installed on Windows systems. Windows users might either set up a dual boot system, or run Linux in a virtual environment. A lightweight Lubuntu with an installation of the PolMine-Toolkit is available with the "PolMine-Distro".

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
```bash
sudo apt-get update
sudo apt-get install r-base
sudo apt-get install libglib2.0-dev
sudo apt-get install pkg-config <- War schon drauf
sudo apt-get install libpcre3 libpcre3-dev <- War schon drauf
sudo apt-get install libcurl4-openssl-dev
sudo apt-get install byacc
sudo apt-get install flex
sudo apt-get install bison
gegebenenfalls sudp apt-get -f install vorher
sudo apt-get install texinfo
sudo apt-get install texlive

sudo apt-get install openjdk-7-jdk
sudo R CMD javareconf

sudo apt-get install r-cran-rjava
```
In R 
install.packages(„plyr“)
install.packages(„tm“)
install.packages(„devtools“)
install.packages(„RUNit“) (falls R out of date -> http://www.sysads.co.uk/2014/07/install-r-base-3-1-1-ubuntu-14-04/)

raus aus R
sudo R CMD INSTALL rcqp

In R
library(„devtools“)
install_github(„ablaette/driller“)
