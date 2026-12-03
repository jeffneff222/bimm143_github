# Class 7: Machine learning 1
Jesse

- [Background](#background)
- [K-means](#k-means)
- [Heirarchical Clustering](#heirarchical-clustering)
- [Principal Component Analysis
  (PCA)](#principal-component-analysis-pca)
  - [Analysis of UK food data](#analysis-of-uk-food-data)
  - [Data import](#data-import)
  - [Pairs plots and heatmaps](#pairs-plots-and-heatmaps)
- [PCA to the rescue](#pca-to-the-rescue)

## Background

Today we will explore some core machine learning methods that are very
popular in bioinformatics. These include **clustering** and
**dimensionality reduction**.

## K-means

The main function in “base R” for K-means clustering is called
`kmeans()`

Before we go too deep let’s make up some “simple” data that we can
cluster and know if we are getting good results or not. To do this, we
can use the `rnorm()` function:

``` r
rnorm(10)
```

     [1]  0.4005618  0.9497294 -0.3250259  1.3841132  0.2249713  0.2696238
     [7] -0.5734919 -0.9371979 -1.0178780  1.3849073

``` r
hist( rnorm(100000))
```

![](Class-7_files/figure-commonmark/unnamed-chunk-2-1.png)

Give me 30 points centered at -3 and a second set with a mean of +3

``` r
tmp <- c(rnorm(30, mean=-3),rnorm(30, mean=3) )

x <- cbind(x=tmp, y=rev(tmp))
x
```

                   x          y
     [1,] -3.0693022  1.5334616
     [2,] -3.2279065  4.6661423
     [3,] -3.4546264  2.3401074
     [4,] -3.9098353  2.9867623
     [5,] -3.2876868  4.0846450
     [6,] -1.6209739  2.8676715
     [7,] -1.7313179  1.1617844
     [8,] -1.7179341  1.8667387
     [9,] -0.1015062  3.1030683
    [10,] -2.9359529  2.9387895
    [11,] -2.8426579  4.6220188
    [12,] -2.8418578  2.2320508
    [13,] -4.1913514  1.6096832
    [14,] -1.9433623  2.1057016
    [15,] -3.6395720  1.5902171
    [16,] -4.2465948  4.7038039
    [17,] -4.6515421  3.9153036
    [18,] -2.7242967  2.4324739
    [19,] -4.0590420  2.7725850
    [20,] -2.7731204  2.0700101
    [21,] -3.3279262  3.4952905
    [22,] -3.2386074  3.1503673
    [23,] -3.0469840  2.8118327
    [24,] -1.1164411  3.3258962
    [25,] -1.6273943  0.9834919
    [26,] -2.5012162  3.3902211
    [27,] -2.7092669  3.6943653
    [28,] -3.0581140  3.2726077
    [29,] -2.0784515  3.4616367
    [30,] -1.9696903  1.7343320
    [31,]  1.7343320 -1.9696903
    [32,]  3.4616367 -2.0784515
    [33,]  3.2726077 -3.0581140
    [34,]  3.6943653 -2.7092669
    [35,]  3.3902211 -2.5012162
    [36,]  0.9834919 -1.6273943
    [37,]  3.3258962 -1.1164411
    [38,]  2.8118327 -3.0469840
    [39,]  3.1503673 -3.2386074
    [40,]  3.4952905 -3.3279262
    [41,]  2.0700101 -2.7731204
    [42,]  2.7725850 -4.0590420
    [43,]  2.4324739 -2.7242967
    [44,]  3.9153036 -4.6515421
    [45,]  4.7038039 -4.2465948
    [46,]  1.5902171 -3.6395720
    [47,]  2.1057016 -1.9433623
    [48,]  1.6096832 -4.1913514
    [49,]  2.2320508 -2.8418578
    [50,]  4.6220188 -2.8426579
    [51,]  2.9387895 -2.9359529
    [52,]  3.1030683 -0.1015062
    [53,]  1.8667387 -1.7179341
    [54,]  1.1617844 -1.7313179
    [55,]  2.8676715 -1.6209739
    [56,]  4.0846450 -3.2876868
    [57,]  2.9867623 -3.9098353
    [58,]  2.3401074 -3.4546264
    [59,]  4.6661423 -3.2279065
    [60,]  1.5334616 -3.0693022

``` r
plot(x)
```

![](Class-7_files/figure-commonmark/unnamed-chunk-4-1.png)

Now try `kmeans()` on this input data `x`

``` r
k <- kmeans(x, centers=2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  2.830769 -2.788151
    2 -2.788151  2.830769

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 60.054 60.054
     (between_SS / total_SS =  88.7 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

To get to the results we can use `K$size` etc. to access each component
result:

> Q. How many points are in each cluster?

``` r
k$size
```

    [1] 30 30

> Q. What “component” of your results object details cluster membership.

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. What “component” of your results object details cluster centers?

``` r
k$centers
```

              x         y
    1  2.830769 -2.788151
    2 -2.788151  2.830769

> Q. Make a results figure of our data with points colored by cluster
> along with cluster centers?

``` r
plot(x, col=k$cluster)
points(k$centers, col="blue",pch=15)
```

![](Class-7_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q. Run kmeans again and cluster into 4 clusters producing a results
> figure with points colored by cluster and showing the cluster centers?

``` r
k4 <- kmeans(x, centers=4)
```

``` r
plot(x, col=k4$cluster)
points(k4$centers, col="blue", pch=15)
```

![](Class-7_files/figure-commonmark/unnamed-chunk-11-1.png)

> **N.B.** You need to tell K-means the number of clusters (i.e set
> `centers=2`)!!

One approach is to try different values for `centers` and then pick the
best one:

``` r
ans <- NULL

for(i in 1:10){
  #cat(i, "\n")
  km <- kmeans(x, centers=i)
  ans <- c(ans, km$tot.withinss)
}
```

``` r
plot(ans, typ="o", xlab="Number of clusters", ylab="Total sum of Squares Distance")
```

![](Class-7_files/figure-commonmark/unnamed-chunk-13-1.png)

## Heirarchical Clustering

The main function in “base” R for Heirarchical Clutering is called
`hclust()`

This function does not take your “raw” data for clustering. You must
first build a “distance matrix” from your data and pass this as input
for `hclust()`.

``` r
d <- dist(x)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline(h=8, col="red")
```

![](Class-7_files/figure-commonmark/unnamed-chunk-15-1.png)

Once we have our `hclust` object (our “tree” or “cluster dendeogram”) we
can “cut” the tree to reveal the clustering pattern:

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

You can use either `h=` or `k=` arguments to `cutree()`

``` r
cutree(hc, k=4)
```

     [1] 1 1 1 1 1 2 2 2 2 1 1 1 1 2 1 1 1 1 1 1 1 1 1 2 2 1 1 1 1 2 3 4 4 4 4 3 3 4
    [39] 4 4 4 4 4 4 4 4 3 4 4 4 4 3 3 3 3 4 4 4 4 4

> Q. Make a plot of input data `x` with your clusters from `hclust()`
> (i.e colored by cluster membership from cutting the tree)?

``` r
grps <- cutree(hc, h=8)
plot(x, col=grps)
```

![](Class-7_files/figure-commonmark/unnamed-chunk-18-1.png)

## Principal Component Analysis (PCA)

PCA is a dimensionality reduction method that is popular for revealing
patterns in complex datasets.

### Analysis of UK food data

Let’s look at some data on eating habits of folks from the UK to see if
there are patterns and trends that have some regions being distinct from
others.

### Data import

The data is made available in CSV format so we can use `read.csv()`:

``` r
x <- read.csv("https://tinyurl.com/UK-foods", row.names=1)
x 
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

> Q1. How many rows and columns are in your new data frame named x? What
> R functions could you use to answer this questions?

``` r
nrow(x)
```

    [1] 17

``` r
ncol(x)
```

    [1] 4

Some plots:

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](Class-7_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q3. Changing what optional argument in the above barplot() function
> results in the following plot?

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](Class-7_files/figure-commonmark/unnamed-chunk-22-1.png)

### Pairs plots and heatmaps

One plot that can be useful for relatively small datasets is a `pairs()`
plot:

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](Class-7_files/figure-commonmark/unnamed-chunk-23-1.png)

> **Key-point**: Even relatively small datasets can prove challenging to
> interpret

Given that it is quite difficult to make sense of even this relatively
small data set. Hopefully, we can clearly see that a powerful analytical
method is absolutely necessary if we wish to observe trends and patterns
in larger datasets.

## PCA to the rescue

The main function in “base” R for PCA is called `prcomp()`:

This function will require the transpose of our dataset

``` r
pca <- prcomp(t(x))
```

We can see how well our PCA results are doing in terms of the *variance
captured* from the original data in each PC.

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

I can see what is in my `pca` result object by:

``` r
attributes(pca)
```

    $names
    [1] "sdev"     "rotation" "center"   "scale"    "x"       

    $class
    [1] "prcomp"

Of these `pca$x` is our main result. We can use it to make a results
figure often called a PCA plot (or score-plot).

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -9.152022e-15
    Wales     -240.52915 -224.646925 -56.475555  5.560040e-13
    Scotland   -91.86934  286.081786 -44.415495 -6.638419e-13
    N.Ireland  477.39164  -58.901862  -4.877895  1.329771e-13

``` r
library(ggplot2)

ggplot(pca$x) + aes(PC1, PC2) + geom_point(col=c("orange","red","blue","darkgreen"))
```

![](Class-7_files/figure-commonmark/unnamed-chunk-28-1.png)

A “loadings” plot can show us how the original dimensions/variables
contribute to our new PC axis. This is detailed in the `pca$rotation`
component of our result object:

``` r
pca$rotation
```

                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.409382587
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.729481922
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.331001134
    Fish                -0.084414983 -0.050754947  0.03906481  0.022375878
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.034512161
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.024943337
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248  0.021396007
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237  0.001606882
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.031153231
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902 -0.017379680
    Processed_Veg       -0.036488269 -0.045451802  0.05289191  0.021250980
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.227657348
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.100043319
    Beverages           -0.026187756 -0.030560542 -0.04135860 -0.018382072
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.222319484
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.273126013
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001890737

``` r
ggplot(pca$rotation) + aes(PC1, row.names(pca$rotation)) + geom_col()
```

![](Class-7_files/figure-commonmark/unnamed-chunk-30-1.png)

> Q7. Complete the code below to generate a plot of PC1 vs PC2. The
> second line adds text labels over the data points.

``` r
# Create a data frame for plotting
df <- as.data.frame(pca$x)
df$Country <- rownames(df)

# Plot PC1 vs PC2 with ggplot
ggplot(pca$x) +
  aes(x = PC1, y = PC2, label = rownames(pca$x)) +
  geom_point(size = 3) +
  geom_text(vjust = -0.5) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()
```

![](Class-7_files/figure-commonmark/unnamed-chunk-31-1.png)

> Q8. Customize your plot so that the colors of the country names match
> the colors in our UK and Ireland map and table at start of this
> document.

``` r
ggplot(pca$x) +
  aes(x = PC1, y = PC2, label = rownames(pca$x)) +
  geom_point(size = 3) +
  geom_text(vjust = -0.5, color=c("orange","red","blue","darkgreen")) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()
```

![](Class-7_files/figure-commonmark/unnamed-chunk-32-1.png)

``` r
ggplot(pca$rotation) +
  aes(x = PC1, 
      y = reorder(rownames(pca$rotation), PC1)) +
  geom_col(fill = "steelblue") +
  xlab("PC1 Loading Score") +
  ylab("") +
  theme_bw() +
  theme(axis.text.y = element_text(size = 9))
```

![](Class-7_files/figure-commonmark/unnamed-chunk-33-1.png)

> Q9: Generate a similar ‘loadings plot’ for PC2. What two food groups
> feature prominantely and what does PC2 mainly tell us about?

``` r
ggplot(pca$rotation) +
  aes(x = PC2, 
      y = reorder(rownames(pca$rotation), PC2)) +
  geom_col(fill = "steelblue") +
  xlab("PC2 Loading Score") +
  ylab("") +
  theme_bw() +
  theme(axis.text.y = element_text(size = 9))
```

![](Class-7_files/figure-commonmark/unnamed-chunk-34-1.png)

The 2 food groups that feature prominantely are soft_drinks and
fresh_potatoes. PC2 mainly tells us about the difference in consumption
for these 2 food groups between the 4 UK countries. Soft_drinks
contribute heavily to a positive PC2 score, while Fresh_potatoes
contribute heavily to a negative PC2 score.
