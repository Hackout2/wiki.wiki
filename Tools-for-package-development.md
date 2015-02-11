The devtools package is currently the best way to develop a package. Download devtools with

```r
install.packages('devtools')
```

If you load the library and run `has_devel()` it should tell you if you need a compiler or not.

```r
library(devtools)
has_devel()
```

This will return `TRUE` if you have a compiler and R can find it. If not, see [here](https://github.com/karthik/dlab-advanced-r/blob/master/installation.md)