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

     [1]  1.7071106 -1.0227100  0.9230558 -1.4782950 -1.6087215  0.3503937
     [7]  1.4370476 -1.6063328 -0.6446906  0.6906627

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
     [1,] -2.2042226  4.3234416
     [2,] -4.4873540  2.5816840
     [3,] -4.4679880  2.9797899
     [4,] -4.2817082  2.6681354
     [5,] -3.1313760  3.2008152
     [6,] -2.6248633  3.8966016
     [7,] -3.1194604  1.9816637
     [8,] -2.6442530  3.5643205
     [9,] -3.5690372  2.8616326
    [10,] -2.1910584  2.0466371
    [11,] -2.1367427  3.2470739
    [12,] -4.1992671  2.5157089
    [13,] -3.9844196  1.6529071
    [14,] -1.4832597  2.9995868
    [15,] -1.8874980  1.6780365
    [16,] -3.6381306  0.7396605
    [17,] -2.6896258  3.0100148
    [18,] -3.2471515  2.5846202
    [19,] -4.0456963  2.2228456
    [20,] -3.0284370  4.4121422
    [21,] -4.4303206  2.8634583
    [22,] -3.2822580 -0.0367978
    [23,] -3.6046977  2.9123000
    [24,] -3.4670828  3.5514631
    [25,] -3.1122857  3.4334269
    [26,] -3.4364589  2.0866657
    [27,] -2.0116973  3.0586299
    [28,] -4.5535114  4.1681362
    [29,] -5.1716392  2.6371460
    [30,] -3.5183747  1.8189234
    [31,]  1.8189234 -3.5183747
    [32,]  2.6371460 -5.1716392
    [33,]  4.1681362 -4.5535114
    [34,]  3.0586299 -2.0116973
    [35,]  2.0866657 -3.4364589
    [36,]  3.4334269 -3.1122857
    [37,]  3.5514631 -3.4670828
    [38,]  2.9123000 -3.6046977
    [39,] -0.0367978 -3.2822580
    [40,]  2.8634583 -4.4303206
    [41,]  4.4121422 -3.0284370
    [42,]  2.2228456 -4.0456963
    [43,]  2.5846202 -3.2471515
    [44,]  3.0100148 -2.6896258
    [45,]  0.7396605 -3.6381306
    [46,]  1.6780365 -1.8874980
    [47,]  2.9995868 -1.4832597
    [48,]  1.6529071 -3.9844196
    [49,]  2.5157089 -4.1992671
    [50,]  3.2470739 -2.1367427
    [51,]  2.0466371 -2.1910584
    [52,]  2.8616326 -3.5690372
    [53,]  3.5643205 -2.6442530
    [54,]  1.9816637 -3.1194604
    [55,]  3.8966016 -2.6248633
    [56,]  3.2008152 -3.1313760
    [57,]  2.6681354 -4.2817082
    [58,]  2.9797899 -4.4679880
    [59,]  2.5816840 -4.4873540
    [60,]  4.3234416 -2.2042226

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
    1 -3.321663  2.722022
    2  2.722022 -3.321663

    Clustering vector:
     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1] 52.50669 52.50669
     (between_SS / total_SS =  91.3 %)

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

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. What “component” of your results object details cluster centers?

``` r
k$centers
```

              x         y
    1 -3.321663  2.722022
    2  2.722022 -3.321663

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

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 1 1 1 1 1 2 1 1 1 1 1 1 1 1 3 3 3 3 3 3 3 3
    [39] 4 3 3 3 3 3 4 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3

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
