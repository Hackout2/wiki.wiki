plotIncidence
-------------
To install it: 
```r
library(devtools)
install_github("Hackout2/time/plotIncidence")
```
To try it:
```r
## try plotIncidence
library(plotIncidence)
example(plotIncidence)

## try mapIncidence 
data(zombie_outbreak)
mapIncidence(head(zombie_outbreak,5000), 3, 
             "x.coord","y.coord", fill.by="gender", 
             zoom=12)
```

linelist2ts
-----------
Micropackage providing the Hagelloch 1861 measles outbreak as obkData object and some extensions of the OutbreakTools::get.incidence function to allow for doBy statements and conversion to xts objects. The demo
shows some basic visualizations of xts/zoo objects (ggplot2, dygraph).
To install it: 
```r
library("devtools")
install_github("Hackout2/time/linelist2ts")
```
To try it:
```r
library("linelist2ts")
demo(sanboxing, package="linelist2ts")
````

# mapData

```r
devtools::install_github("hackout2/mapData")
```
