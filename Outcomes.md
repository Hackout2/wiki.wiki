##New packages

### incidence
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



### mapData
* **Package name:** mapData
* **URL:** [https://github.com/Hackout2/mapData](https://github.com/Hackout2/mapData)
* **Status:** Can't be installed.
* **Can be installed:** no
* **Passes the check:** no
* **Short description:**  A set of helper functions to manipulate outbreak data in preparation for interactive mapping



### mapR
* **Package name:** mapR (but I think something like epimap would fit better)
* **URL:** [https://github.com/Hackout2/mapR](https://github.com/Hackout2/mapR)
* **Status:** Needs more work, debugging and documentation. Some ideas still have to be implemented...
* **Can be installed:** no
* **Passes the check:** no
* **Short description:** A set of functions to quickly and easily create interactive maps based on Leaflet. Designed to work with mapData via sp objects. Also implements some functions to convert more complex objects (like contourlines, graphs, ...) into sp object - this can be interesting beyond epidemiological applications.



### EpiJSON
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


### OutbreakExplorer
* **Package name:** OutbreakExplorer
* **URL:** [https://...](https://...)
* **Status:** package still needs to be organised (documentation incomplete/absent); stand-alone R functions good or nearly so; shiny app working well, but still needs some work: adding code to (i) enable users to import their own data, (ii) enable users to export/save graphics they have created, (iii) minor modifications to the outbreaker actionButton functionality to allow users to start/stop outbreaker when they wish. 
* **Can be installed:** yes/no (NO)
* **Passes the check:** yes/no (NO)
* **Short description:** what does your package do? 

[**BREF:] OutbreakExplorer is a package containing tools for the visualisation and analysis of contact data collected during disease outbreaks. Additionally, through integration with package outbreaker, OutbreakExplorer allows users to reconstruct the most likely path of transmission within any given contact network based on available genetic sequence and epi data. 

[**MORE DETAILED:] The package contains both stand-alone R functions as well as a shiny-based graphical user interface for these functions. User-submitted contact data can be represented in contact network graphs, whose change over time can be visualised (i) in a sequence of snapshot plots or as a movie composed of these snapshots [in the stand-alone R functions] and (ii) by either selecting a specific date or moving a slider between days [in the shiny app]. Network data can also be summarised in data tables. Three additional types of plots can be produced, showing: (i) incidence, (ii) degree distributions, (iii) bubble plots. Finally, once contact network data has been plotted, OutbreakExplorer can also be used to run the function outbreaker (from R package outbreaker) which reconstructs the likely path of transmission between individuals in the network based on available genetic sequence and epi data. 




### epiwidget
* **Package name:** epiwidget
* **Maintainer:** [Simon Frost](https://github.com/sdwfrost)
* **URL:** [http://github.com/sdwfrost/epiwidgets](http://github.com/sdwfrost/epiwidgets)
* **Status:** can be installed
* **Can be installed:** yes
* **Passes the check:** unknown
* **Short description:** useful html widgets for epidemics analysis; includes interactive phylogeny visualisation

```r
library(devtools)
install_github("sdwfrost/epiwidget")
```

Examples can be found [there](http://github.com/sdwfrost/epiwidgets/blob/master/vignettes/getting_started.Rmd).


### epiphylo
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

### pegas
The analysis of haplotypes (unique sequences) from sets of DNA data has been greatly improved during the hackathon.


***
##Non-packaged code




***
##Other contributions

### The *EpiJSON* format
The EpiJSON data format facilitates the use and structured interchange of epidemiological information in an unambiguous way independent of programming language, resolving problems related with having multiple data formats.
See further information on the [R-epi project page](https://sites.google.com/site/therepiproject/resources/the-unified-epi-format) and in the description of the EpiJSON package above. 
