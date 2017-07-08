# General Hybrid Clustering

## Source
The source of codes are available in GitHub and using the following code can be upload in in R 
```
source('https://raw.githubusercontent.com/saeidamiri1/GHC/master/SHC.R')
```

##  Spiral data 
The spiral data is non-convex data 
 from Github

```
datasource <- "https://github.com/saeidamiri1/GHC/blob/master/SPIRAL.RData?raw=true"
load(url(datasource))
Spiral
plot(Spiral)
```
![plotofdata](https://github.com/saeidamiri1/GHC/blob/master/Rplot.jpeg)

## Necessary libraries
The calculation might be time consuming for big data, the codes run parallely, load the following libraries 

```
library("foreach")
library("doParallel")
```

# To find the cluster of size of 3
CLUS<-SHC(Spiral,3,B=200)
CLUS
plot(Spiral,col=CLUS)


# To estimate the size of clusters
EK(Spiral,B=200)

