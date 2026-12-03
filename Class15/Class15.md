# Class 15: Launching AWS instances
Jesse Yang

> Q1. What does the star character accomplish in gunzip \*.faa.gz
> command here? Ask Barry, or your class neighbor, if you are not sure!

The star character tells the comamand to unzip anything ending in
.faa.fz here. This way, you don’t need to unzip all the files one by
one.

> Q2. How many sequences are in this mouse.1.protein.faa file? Hint: Try
> using grep to figure this out…

Using grep -c “^\>” mouse.1.protein.faa, I found that there are 57055
sequences in this mouse.1.protein.faa file.

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

If you run the above head command without the \>mm-first.fa part, the
output, the first 11 lines of the file, would be shown directly in the
terminal rather than being saved to a file. This is because \> tells the
computer to save the output into the file mm-first.fa.

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

If we used \>\> mm-first.fa, the output would be added to the end of the
existing file. When using one \>, the output would overwrite the
existing file. We can run \>\> multiple times and add the output to the
end of the file each time.

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

To determine how many sequences are in the mm-second.fa file, I would
run grep -c “\>” mm-second.fa, which gave me an output of 95. This
command counts the number of lines containing \>, and each \> indicates
there is a new sequence.

> Q6. From reading your results into R how many alignments did we
> generate statistics for in total?

``` r
res <- read.delim("mm-second.x.zebrafish.tsv", header=FALSE)

# Set the column names
colnames(res) <- c("qseqid", "sseqid", "pident",
                   "length", "mismatch", "gapopen",
                   "qstart", "qend", "sstart",
                   "send", "evalue", "bitscore")

nrow(res)
```

    [1] 52447

We generated statistics for a total of 52447 alignments.

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

``` r
library(ggplot2)

ggplot(res, aes(x = bitscore)) +
  geom_histogram(bins = 30)
```

![](Class15_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

The histogram shows a slightly right skewed distribution. Most bitscores
fall between 150 and 300, and the highest frequency is around 200-250.
There are also not too many alignments with very high bitscores, which
shows that only a small proportion of the alignments have very strong
matches. The six number summary statistics are min: 26.2, 1st Quarter:
184.0, Median: 225.0, Mean: 223.3, 3rd Quarter: 266.0, and Max: 897.0.

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

``` r
ggplot(res, aes(x = pident, y = bitscore)) +
  geom_point() +
  labs(x = "Percent Identity", y = "Bitscore")
```

![](Class15_files/figure-commonmark/unnamed-chunk-4-1.png)

Our graph shows there isn’t really a straightforward relationship
between percent identity and bitscore. Bitscores are only somewhat
related to percent identity because bitscores take both the percent
identity and the length of the alignment into account. This proves the
relationship isn’t straightforward.

> Q9. Finally, generate the following plot with associated trend line?

Hint: The “alignment length” is in the length column. You could also
estimate it from qend - qstart; why are these two not quite the same?

``` r
ggplot(res, aes(x = pident * length, y = bitscore)) +
  geom_point(alpha = 0.2, size = 2) +
  geom_smooth(method = "lm", se = FALSE,
              color = "red", linewidth = 1.5) +
  labs(x = "Percent Identity * Alignment Length",
       y = "Bit Score")
```

    `geom_smooth()` using formula = 'y ~ x'

![](Class15_files/figure-commonmark/unnamed-chunk-5-1.png)

The “alignment length” and qend-qstart are not the same because the
length column includes gaps in the alignment, while qend - qstart does
not. qend - qstart is also one less than the actual sequence length
because it doesn’t count the starting position.

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

``` r
ggplot(res, aes(x = pident * length, y = -log(evalue))) +
  geom_point(alpha = 0.2, size = 2) +
  geom_smooth(method = "lm", se = FALSE,
              color = "red", linewidth = 1.5) +
  labs(x = "Percent Identity * Alignment Length",
       y = "-log(E-value)")
```

    `geom_smooth()` using formula = 'y ~ x'

    Warning: Removed 284 rows containing non-finite outside the scale range
    (`stat_smooth()`).

![](Class15_files/figure-commonmark/unnamed-chunk-6-1.png)

We typically work with -log values because E-values are often very
small. Taking -log(E-Value) makes them easier to visualize and compare.
This also turns smaller E-values, which represent better matches, into
larger positive numbers.
