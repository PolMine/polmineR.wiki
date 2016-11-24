# Installation
## System requirements
The polmineR package can be installed on:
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

If R is not yet installed, you can download R from the R website: [[http://www.R-Project.org]]
Alternatively, you can install R via apt-get. As some packages may require a recent R version, make sure you have one of the R mirrors in your sources list first (see also [[https://cran.rstudio.com/bin/linux/ubuntu/]]).
```
sudo sh -c 'echo "deb https://cran.rstudio.com/bin/linux/ubuntu xenial/" >> /etc/apt/sources.list'
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9
```

Then install R:

```
sudo apt-get update
sudo apt-get install r-base r-base-dev
```

Using polmineR in the RStudio IDE is highly recommended. You can get RStudio either from the website of RStudio ([[https://www.rstudio.com]]), or do it in the terminal. Make sure that you get the most recent release!
```
sudo apt-get install gdebi-core
wget https://download1.rstudio.org/rstudio-1.0.44-amd64.deb
sudo gdebi -n rstudio-1.0.44-amd64.deb
rm rstudio-1.0.44-amd64.deb
```

The rcqp package is a crucial dependency of the polmineR package, and it requires a set of C libraries to be installed. The easiest way to install these libraries is to use the apt-get mechanism:

```sh
sudo apt-get install libglib2.0-0 libglib2.0-dev
sudo apt-get install libpcre3 libpcre3-dev
sudo apt-get install flex bison
```


Open R and install dependencies of rcqp, and finally rcqp:
```R
install.packages(pkgs = c("RUnit", "plyr"))
install.packages("slam") # caution - the slam package may require R version 3.3.1 or higher
install.packages("tm")
install.packages("rcqp")
```

Now polmineR can be installed. To install the release available at CRAN:
```
install.packages("polmineR")
```

Development versions of the package are available at GitHub. You either clone the repo, or use the devtools-mechanism to install the package

```R
install.packages("devtools") # if devtools is not yet installed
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