# K-means
Welcome on wiki page of K-means clustering algorithm. Main target is preparing our own implementation of K-meas clustering algorithm in object oriented script language like Python.

## Description
The KMeans algorithm clusters data by trying to separate samples in n groups of equal variance, minimizing a criterion known as the inertia or within-cluster sum-of-squares. This algorithm requires the number of clusters to be specified. It scales well to large number of samples and has been used across a large range of application areas in many different fields.

The k-means algorithm divides a set of _N_ samples _X_ into _K_ disjoint clusters _C_, each described by the mean \mu_j of the samples in the cluster. The means are commonly called the cluster “centroids”; note that they are not, in general, points from _X_, although they live in the same space. The K-means algorithm aims to choose centroids that minimise the inertia, or within-cluster sum of squared criterion:

# K-means
Welcome on wiki page of K-means clustering algorithm. Main target is preparing our own implementation of K-meas clustering algorithm in object oriented script language like Python.

## Description
The KMeans algorithm clusters data by trying to separate samples in n groups of equal variance, minimizing a criterion known as the inertia or within-cluster sum-of-squares. This algorithm requires the number of clusters to be specified. It scales well to large number of samples and has been used across a large range of application areas in many different fields.

The k-means algorithm divides a set of _N_ samples _X_ into _K_ disjoint clusters _C_, each described by the mean \mu_j of the samples in the cluster. The means are commonly called the cluster “centroids”; note that they are not, in general, points from _X_, although they live in the same space. The K-means algorithm aims to choose centroids that minimise the inertia, or within-cluster sum of squared criterion:

<div class="math">
<p><img src="../_images/math/2e3526606b55cca21af4da96b580df78d6485cb4.png" alt="\sum_{i=0}^{n}\min_{\mu_j \in C}(||x_j - \mu_i||^2)"/></p>
</div>