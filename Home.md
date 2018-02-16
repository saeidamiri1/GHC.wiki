# General Hybrid Clustering
Clustering is an unsupervised technique used to find underlying structure in a dataset by grouping
data points into subsets that are as homogeneous as possible, clustering is a widely used unsupervised technique for identifying natural classes within a set of data. (Amiri et al. (2018))[https://arxiv.org/pdf/1503.01183v2.pdf]  proposed a clustering technique for general clustering problems including those that have non-convex clusters. The proposed is fully nonparametric and it generates  clusters for a given desired number of clusters K.  They also discussed a method to estimate the number of clusters, the codes of finding clusters (```SHC(observation,K,B=200,knmin,knmax)```) and estimating the size  of cluster (```EK(observation,B=200,knmin,knmax)```) are implemented in R and easily can be used, these two codes using a non-convex data is explained in the below.   

## Source
The source of codes are available in GitHub and using the following code can be uploaded in R 
```
> source('https://raw.githubusercontent.com/saeidamiri1/GHC/master/SHC.R')
```

Also the following libraries to run the calculation parallely, 

```
> library("foreach")
> library("doParallel")
```

##  Spiral data 
To describe the codes, we used the spiral data which is non-convex data, the following codes download and plot it

```
> datasource <- "https://github.com/saeidamiri1/GHC/blob/master/SPIRAL.RData?raw=true"
> load(url(datasource))
> Spiral
> plot(Spiral)
```
<img src="https://github.com/saeidamiri1/GHC/blob/master/Rplot.jpeg" width="300">


# Run the Cluster 
The method of find clustering is refereed to as  Stabilized Hybrid Clustering (SHC) and its steps is presented in Algorithm 2,

<img src="https://github.com/saeidamiri1/GHC/blob/master/algorithm1.png">

The technique is fully nonparametric, and need a desired size and number of iterations. The plot of data shows a cluster of size three might be appropriate to show the underlying structure, the following codes  run the clustering method for the size of #3 and 200 iterations,  obviously the method can recognize the underlying pattern.  Concerning B, run the code with different Bs and if you see huge different in result, increase the number of iterations. 

```
> knmin0<-2
> knmax0<-floor(dim(Spiral)[1]/5)
> knmax0
[1] 62
> CLUS<-SHC(Spiral,3,B=200,knmin=knmin0,knmax=knmax0)
```

```
> # plot the dendrogram 
> plot(hclust(CLUS[[1]],method="single"),h=-1)
```

<img src="https://github.com/saeidamiri1/GHC/blob/master/Rplot01.jpeg" width="500">

```
> # print the assigned clusters to observation
> print(CLUS[[2]])
  [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
 [42] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
 [83] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2
[124] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2
[165] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2
[206] 2 2 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3
[247] 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3
[288] 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3
```
```
# plot the data with the assigned clusters
plot(Spiral,col=CLUS[[2]])
```
<img src="https://github.com/saeidamiri1/GHC/blob/master/Rplot02.jpeg" width="300">


It is of interest to run the proposed method for a cluster of #4,  the following shows the codes and the clusters, 

```
> CLUS<-SHC(Spiral,4,B=200,knmin=knmin0,knmax=knmax0)
> plot(Spiral,col=CLUS[[2]])
```

<img src="https://github.com/saeidamiri1/GHC/blob/master/Rplot03.jpeg" width="300">



##  Size of clusters
Amiri, S., Clarke, B, Clarke, J. & Koepke, H.A. (2018) also discussed a technique to estimate the size of clusters, it is presented in Algorithm 2,

<img src="https://github.com/saeidamiri1/GHC/blob/master/algorithm2.png">

The codes of algorithm is packed in the function of ```EK() ```, the following code shows the function of estimating the size of clusters.  

```
> KCLUS<-EK(Spiral,B=200,knmin=knmin0,knmax=knmax0)
[1] 3
```

```
# plot the dendrogram 
> plot(hclust(KCLUS[[1]],method="single"),h=-1)
```
<img src="https://github.com/saeidamiri1/GHC/blob/master/Rplot04.jpeg" width="500">


```
> # print the assigned clusters to observation
> print(KCLUS[[2]])
[1] 3
```


### References 
Amiri, S., Clarke, B, Clarke, J. & Koepke, H.A. (2018). A General Hybrid Clustering Technique.
