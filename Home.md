# K-means
Welcome on wiki page of K-means clustering algorithm. Main target is preparing our own implementation of K-meas clustering algorithm in object oriented script language like Python.

To perform this algorithm you are suppose to run _**skeleton.py**_ module. Documents to be clustered are situated inside _**input**_ directory. From file _**useless_words.txt**_ are taken the most common words in English, which won't be processed. Then documents are loaded from categories and histogram of words frequency is made for each one. 
At this point algorithm is executed and output data are presented in _**output.txt**_ file in below form:

![](https://github.com/kchrusci/k-means/blob/master/docs/wiki/output-screen.jpg)

Logger info is used in purpose of logging information, so stdout is redirected on stdin of _**info.log**_ file

## Description from scikit-learn
The K-means algorithm clusters data by trying to separate samples in n groups of equal variance, minimizing a criterion known as the inertia or within-cluster sum-of-squares. This algorithm requires the number of clusters to be specified. It scales well to large number of samples and has been used across a large range of application areas in many different fields.

The k-means algorithm divides a set of _N_ samples _X_ into _K_ disjoint clusters _C_, each described by the mean \mu_j of the samples in the cluster. The means are commonly called the cluster “centroids”; note that they are not, in general, points from _X_, although they live in the same space. The K-means algorithm aims to choose centroids that minimise the inertia, or within-cluster sum of squared criterion:

<pre><div class="math">
<p><img src="http://scikit-learn.org/stable/_images/math/2e3526606b55cca21af4da96b580df78d6485cb4.png"</p>
</div></pre>


Inertia, or the within-cluster sum of squares criterion, can be recognized as a measure of how internally coherent clusters are. It suffers from various drawbacks:
* Inertia makes the assumption that clusters are convex and isotropic, which is not always the case. It responds poorly to elongated clusters, or manifolds with irregular shapes.
* Inertia is not a normalized metric: we just know that lower values are better and zero is optimal. But in very high-dimensional spaces, Euclidean distances tend to become inflated (this is an instance of the so-called “curse of dimensionality”). Running a dimensionality reduction algorithm such as PCA prior to k-means clustering can alleviate this problem and speed up the computations.

![](https://github.com/kchrusci/k-means/blob/master/docs/wiki/plot_kmeans_assumptions_001.png)

K-means is often referred to as Lloyd’s algorithm. In basic terms, the algorithm has three steps. The first step chooses the initial centroids, with the most basic method being to choose k samples from the dataset X. After initialization, K-means consists of looping between the two other steps. The first step assigns each sample to its nearest centroid. The second step creates new centroids by taking the mean value of all of the samples assigned to each previous centroid. The difference between the old and the new centroids are computed and the algorithm repeats these last two steps until this value is less than a threshold. In other words, it repeats until the centroids do not move significantly.

![](https://github.com/kchrusci/k-means/blob/master/docs/wiki/plot_kmeans_digits_001.png)