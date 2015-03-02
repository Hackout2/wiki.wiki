##New packages

#### incidence
* **Package name:** incidence
* **Maintainer:** [Thibaut Jombart](https://github.com/thibautjombart)
* **URL:** [https://github.com/Hackout2/incidence](https://github.com/Hackout2/incidence)
* **Status:** shiny bit needs more work, disabled for now
* **Can be installed:** yes.
* **Passes the check:** yes.
* **Short description:** computation and visualisation of incidence.

Demo code:
```r
## install package
library(devtools)
install_github("Hackout2/incidence")

## try plotIncidence
library(incidence)
example(plotIncidence)

## try mapIncidence 
data(zombie_outbreak)
mapIncidence(head(zombie_outbreak,20000), 3, "x.coord","y.coord",
             fill.by="gender", jitter=0, zoom=15)
```



#### mapData
* **Package name:** mapData
* **URL:** [https://github.com/Hackout2/mapData](https://github.com/Hackout2/mapData)
* **Status:** Can't be installed.
* **Can be installed:** no
* **Passes the check:** no
* **Short description:**  A set of helper functions to manipulate outbreak data in preparation for interactive mapping



### other package - mapR
* **URL:** [https://...](https://...)
* **Status:** all good, xxx needs more work, etc.
* **Can be installed:** yes/no
* **Passes the check:** yes/no
* **Short description:** what does your package do?



#### EpiJSON
* **Package name:** EpiJSON
* **Maintainer:** [Andy South](https://github.com/AndySouth), [Tom Finnie](https://github.com/twomagpi)
* **URL:** [https://github.com/Hackout2/format](https://github.com/Hackout2/format)
* **Status:** conversions that are in do work, still a couple to do. Workflows need to be developed linking this to other packages. Code needs checking and add warnings and protection. More documentation needed. Unit tests using testthat. I think good few days work to get this to a level where we can push it to people.
* **Can be installed:** yes
* **Passes the check:** yes
* **Short description:** EpiJSON the format is a well-defined yet flexible JSON format for storing epidemiological data, particularly that relating to infectious disease outbreaks. EpiJSON the R package supplies a class and functions to convert between the EpiJSON format and other formats such as obkData, data.frame and sp spatial objects.

Demo code:
```r
## install package
library(devtools)
install_github("Hackout2/format/EpiJSON",build_vignettes=TRUE)

## view vignette
vignette( "EpiJSON_Vignette", package = "EpiJSON")
```


#### other package - contacts
* **Package name:** ???
* **URL:** [https://...](https://...)
* **Status:** all good, xxx needs more work, etc.
* **Can be installed:** yes/no
* **Passes the check:** yes/no
* **Short description:** what does your package do?




#### other package - interactive phylogenies
* **Package name:** ???
* **URL:** [https://...](https://...)
* **Status:** all good, xxx needs more work, etc.
* **Can be installed:** yes/no
* **Passes the check:** yes/no
* **Short description:** what does your package do?



#### epiphylo
* **Package name:** epiphylo
* **Maintainer:** [Emmanuel Paradis](https://github.com/emmanuelparadis)
* **URL:** [https://github.com/Hackout2/epiphylo](https://github.com/Hackout2/epiphylo)
* **Status:** all good, function names are provisional
* **Can be installed:** yes.
* **Passes the check:** (to be tested).
* **Short description:** graphical exploration of genetic data from outbreaks.

Demo code:
```r
## install package
library(devtools)
install_github("Hackout2/epiphylo")

## try epiphylo
library(epiphylo)
data(ToyOutbreak)
alignment_explorer(ToyOutbreak)
tree_obkData(ToyOutbreak)
tree_time_2(ToyOutbreak)
```


***
##Contributions to existing packages

#### pegas
The analysis of haplotypes (unique sequences) from sets of DNA data has been greatly improved during the hackathon.


***
##Non-packaged code




***
##Other contributions

#### The *EpiJSON* format
The EpiJSON data format facilitates the use and structured interchange of epidemiological information in an unambiguous way independent of programming language, resolving problems related with having multiple data formats.
See further information on the [R-epi project page](https://sites.google.com/site/therepiproject/resources/the-unified-epi-format) and in the description of the EpiJSON package above. 
