# General Hybrid Clustering

## Source
The source of codes are available in GitHub and using the following code can be upload in in R 
```
> source('https://raw.githubusercontent.com/saeidamiri1/GHC/master/SHC.R')
```

##  Spiral data 
The spiral data is non-convex data from Github

```
> datasource <- "https://github.com/saeidamiri1/GHC/blob/master/SPIRAL.RData?raw=true"
> load(url(datasource))
> Spiral
> plot(Spiral)
```
![plotofdata](https://github.com/saeidamiri1/GHC/blob/master/Rplot.jpeg){:height="24px" width="48px"}

## Necessary libraries
The calculation might be time consuming for big data, the codes run parallely, load the following libraries 

```
> library("foreach")
> library("doParallel")
```

# Cluster 
The technique is completely nonparametric, to find the cluster determine the number of clus and number of  iterations. 
The following codes find a cluster of size #3

```
> CLUS<-SHC(Spiral,3,B=200)
> CLUS
> plot(Spiral,col=CLUS)
```
![plotofdata1](https://github.com/saeidamiri1/GHC/blob/master/Rplot01.jpeg)


It is of interest to run the proposed method for a cluster of #4, 

```
> CLUS<-SHC(Spiral,4,B=200)
> CLUS
> plot(Spiral,col=CLUS)
```

![plotofdata2](https://github.com/saeidamiri1/GHC/blob/master/Rplot02.jpeg)



##  size of clusters
Amiri et al. (2017) discussed a technique to estimate the size of clusters,  the function of ```EK() `` can provide an estimate,  

```
> EK(Spiral,B=200)
[1] 3
```

### References 
Amiri, S., Clarke, B, Clarke, J. & Koepke, H.A. (2017). A General Hybrid Clustering Technique.
