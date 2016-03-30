## Building R package on RStudio, hosted on GitHub

One extremely useful way to use the dynamic duo of RStudio+Github is in writing your own personal R package. Quit thinking about R packages as one big unified project with a single scientific aim, meant to be published on CRAN. Start thinking about them as collections of functions and code that you use frequently and/or modify often. 

Even if you have just a few functions, wrapping them up into your own personal R package will save you loads of time in your day-to-day workflow. It doesn't have to be about sharing your code, though if that's your eventual aim, you'd already be set up to do so. With the help of the two packages `devtools` and `roxygen2`, the process is dead simple. 

_Taken from: http://hilaryparker.com/2014/04/29/writing-an-r-package-from-scratch/)_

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

"cats" will be its own directory, containing the following (currently all empty):
* DESCRIPTION file
* NAMESPACE file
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

These comments will later be compiled into the correct format for package documentation, enabled by the package `roxygen2`.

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

This automatically adds in the .Rd files to the man directory, and adds a NAMESPACE file to the main directory. You can read up more about these, but in terms of steps you need to take, you really don’t have to do anything further.

#### Install the package to view how it works

```bash
setwd("..")
install("cats")
```

Congratulations! You have a real, working R package. Now, every time you add a function, don't forget to submit `document()` when you're ready, and reinstall.  

#### Make the package a GitHub repo

Since this package was create as an RStudio project, you can easily turn it into a GitHub repo. Then anyone who wants to use your package can install it with two lines of code. 

```R
#library(devtools)
install_github('cats', 'fayezor')
```
