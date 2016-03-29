## Building R package on RStudio, hosted on GitHub

Taken from: http://hilaryparker.com/2014/04/29/writing-an-r-package-from-scratch/

#### Install necessary packages

```R
install.packages("devtools")
library("devtools")
devtools::install_github("klutometis/roxygen")
library(roxygen2)
```

#### Create directory for package

Within some parent directory in RStudio, create the R package cats.
```R
setwd("parent_directory")
create("cats)
```

"cats" will be its own directory, containing the following:
* DESCRIPTION file
* man directory
* R directory

#### Add functions

Create the following function, and save as `cat_function.R` in the `R` directory. 
```R
cat_function <- function(love=TRUE){
    if(love==TRUE){
        print("I love cats!")
    }
    else {
        print("I am not a cool person.")
    }
}
```

#### Add documentation 

Open `cat_function.R` back up, and add these specially formatted comments at the top. 

```R
#' A Cat Function
#'
#' This function allows you to express your love of cats.
#' @param love Do you love cats? Defaults to TRUE.
#' @keywords cats
#' @export
#' @examples
#' cat_function()
 
cat_function <- function(love=TRUE){
    if(love==TRUE){
        print("I love cats!")
    }
    else {
        print("I am not a cool person.")
    }
}
```

#### Process your documentation 

```R
setwd("./cats")
document()
```

#### Install the package to view how it works


#### Make the package a GitHub repo

```R
install_github('cats', 'fayezor')
```
