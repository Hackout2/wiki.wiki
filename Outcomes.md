##New packages

### incidence
* **Package name:** incidence
* **URL:** [https://github.com/Hackout2/incidence](https://github.com/Hackout2/incidence)
* **Status:** shiny bit needs more work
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
mapIncidence(head(zombie_outbreak,20000), 3, 
             "x.coord","y.coord", fill.by="gender", 
             jitter=0, zoom=15)
```

##Contributions to existing packages

##Non-packaged code

##Other contributions
