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



#### other package - maps (two packages; mapR and mapData
* **Package name:** mapData
* **URL:** [https://github.com/Hackout2/mapData](https://github.com/Hackout2/mapData)
* **Status:** Needs some fixes to install and pass checks properly.
* **Can be installed:** yes/no
* **Passes the check:** no
* **Short description:**  A set of helper functions to manipulate outbreak data in preparation for interactive mapping

* **Package name:** mapR
* **URL:** [https://...](https://...)
* **Status:** all good, xxx needs more work, etc.
* **Can be installed:** yes/no
* **Passes the check:** yes/no
* **Short description:** what does your package do?



#### other package - format
* **Package name:** ???
* **URL:** [https://...](https://...)
* **Status:** all good, xxx needs more work, etc.
* **Can be installed:** yes/no
* **Passes the check:** yes/no
* **Short description:** what does your package do?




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




***
##Contributions to existing packages




***
##Non-packaged code




***
##Other contributions

#### The *EpiJson* format
...
