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

If R is not yet installed open the terminal and install the following:
```sh
sudo apt-get update
sudo apt-get install libglib2.0-dev
sudo apt-get install libssl-dev
sudo apt-get install libcurl4-openssl-dev
```

You can install R via apt-get:
```
sudo apt-get install r-base
```
Or you can download R from the developers site: [[http://www.R-Project.org]] 
We also recommend the installation of R-Studio: [[https://www.rstudio.com]]

Open R and install dependencies of rcqp:
```R
install.packages(“RUnit“)
install.packages(“devtools“)
install.packages(“plyr“)
install.packages(“tm“)
install.packages("rcqp")
```

Now polmineR can be installed. You can install the release available at CRAN, 
or install the development version as follows:
```R
library(“devtools“)
devtools::install_github(„PolMine/polmineR“)
```

## Installation on Mac

Before installing polmineR on Mac OS you need to install:  
  - Xcode (Install via Mac App Store)
  - R ([[http://www.r-project.org]])
  - Macports ([[https://www.macports.org]])  

Reboot your Mac. After the reboot open the terminal again and install the Command Line Tool for Xcode:
```sh
xcode-select -- install
```
When Xcode has successfully updated go back to the terminal:

```sh
sudo port -v selfupdate
sudo port install glib2
sudo port install pkgconfig
sudo port install pcre
```
Open R, install dependencies and rcqp in the following order:
```R
install.packages(“RUnit“)
install.packages(“devtools“)
install.packages(“plyr“)
install.packages(“tm“)
install.packages("rcqp")
```

Now polmineR can be installed. To install the development version,
proceed as follows:
```R
library(“devtools“)
devtools::install_github(„PolMine/polmineR“)
```