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


## Basics of package creation

With devtools, creating a new package is easy. Begin by `cd`ing into the dir where you intend to start. Then run

```r
create("name_of_package")
```

This will create a new folder called `name_of_package` and write out a basic structure. Next write your R code under the R folder with files ending in `.R`. 

### roxygen tags

This is the basic set up for writing documentation using roxygen tags

```r
#'<brief desc>
#'
#'<full description>
#' @param x <what param does>
#' @param  y <what param does>
#' @export
#' @examples \dontrun{
#' 
#'}
add <- function(x, y) {
 # code goes here
}
```
