To be able to install DepecheR straight from this site, you first need to install a package called **devtools**:
Type this into your R console:
install.packages("devtools")
library(devtools)
Then you can install it: 
install.github("theorell/DepecheR")

To start using the package, you have to type: 
library(DepecheR)

To get an overview of the packages functions and their respective help pages, type: 
help(packages="DepecheR")

If you are interested in a specific function, you just type ?"thefunctioninquestion", as usual in R. 

Hope this helps and that it works nicely for you! Otherwise, please tell us, and we will try to make it work better. 