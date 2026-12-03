# Class 16: Analyzing sequencing data in the cloud
Jesse Yang

## Background

In this class, we will learn how to analyze sequencing data in the cloud
using AWS.

To start a new instance we will visit https://awsed.ucsd.edu/

chmod 400 “bioinf_jy521582.pem” ssh -i “bioinf_jy521582.pem”
ubuntu@ec2-100-23-128-209.us-west-2.compute.amazonaws.com

KEY=~/Downloads/bioinf_jy521582.pem.
SERVER=ubuntu@ec2-100-23-128-209.us-west-2.compute.amazonaws.com

> Q2. Can we transfer a file from our new AWS computer back to my
> laptop?

In a new terminal on my laptop, I will: First move cd to where my
keyfile is cd ~/Downloads

Check the cd with pwd

Then run the scp connection command: scp -i \$KEY \$SERVER:remote_file
local_file scp -i “bioinf_jy521582.pem”
ubuntu@ec2-100-23-128-209.us-west-2.compute.amazonaws.com:test.md .

> Q3. Can I copy/transfer a local file to my remote AWS?

Go to where the file is cd ~/Downloads. Then check the file is there
with ls. Now run scp to the remote machine

scp -i \$KEY local.md \$SERVER:. scp -i “bioinf_jy521582.pem” local.md
ubuntu@ec2-100-23-128-209.us-west-2.compute.amazonaws.com:.

> Q4. Can I transfer a local file to my remote AWS instance and name it
> torture.md?

scp -i “bioinf_jy521582.pem” local.md
ubuntu@ec2-100-23-128-209.us-west-2.compute.amazonaws.com:torture.md

## STOP AWS Instance

## Downstream analysis

``` r
library(tximport)

folders <- dir(pattern="_quant$")
samples <- sub("_quant", "", folders)
files <- file.path(folders, "abundance.h5")
names(files) <- samples

txi.kallisto <- tximport(files, type = "kallisto", txOut = TRUE)
```

    1 2 3 4 

``` r
head(txi.kallisto$counts)
```

                    SRR2156848 SRR2156849 SRR2156850 SRR2156851
    ENST00000539570          0          0    0.00000          0
    ENST00000576455          0          0    2.62037          0
    ENST00000510508          0          0    0.00000          0
    ENST00000474471          0          1    1.00000          0
    ENST00000381700          0          0    0.00000          0
    ENST00000445946          0          0    0.00000          0

``` r
colSums(txi.kallisto$counts)
```

    SRR2156848 SRR2156849 SRR2156850 SRR2156851 
       2563611    2600800    2372309    2111474 

``` r
sum(rowSums(txi.kallisto$counts)>0)
```

    [1] 94561

``` r
to.keep <- rowSums(txi.kallisto$counts) > 0
kset.nonzero <- txi.kallisto$counts[to.keep,]
```

``` r
keep2 <- apply(kset.nonzero,1,sd)>0
x <- kset.nonzero[keep2,]
```

## PCA

``` r
pca <- prcomp(t(x), scale=TRUE)
```

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3   PC4
    Standard deviation     183.6379 177.3605 171.3020 1e+00
    Proportion of Variance   0.3568   0.3328   0.3104 1e-05
    Cumulative Proportion    0.3568   0.6895   1.0000 1e+00

``` r
plot(pca$x[,1], pca$x[,2],
     col=c("blue","blue","red","red"),
     xlab="PC1", ylab="PC2", pch=16)
```

![](Class-16_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q. Use ggplot to make a similar figure of PC1 vs PC2 and a separate
> figure PC1 vs PC3 and PC2 vs PC3.

``` r
library(ggplot2)
library(ggrepel)

mycols <- c("blue","blue","red","red")

ggplot(pca$x) +
  aes(PC1, PC2, label=rownames(pca$x)) +
  geom_point( col=mycols ) +
  geom_text_repel( col=mycols ) +
  theme_bw()
```

![](Class-16_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
mycols <- c("blue","blue","red","red")

ggplot(pca$x) +
  aes(PC1, PC3, label=rownames(pca$x)) +
  geom_point( col=mycols ) +
  geom_text_repel( col=mycols ) +
  theme_bw()
```

![](Class-16_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
mycols <- c("blue","blue","red","red")

ggplot(pca$x) +
  aes(PC2, PC3, label=rownames(pca$x)) +
  geom_point( col=mycols ) +
  geom_text_repel( col=mycols ) +
  theme_bw()
```

![](Class-16_files/figure-commonmark/unnamed-chunk-12-1.png)
