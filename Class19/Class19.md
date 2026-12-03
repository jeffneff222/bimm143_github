# Class 19: Pertussis
Jesse Yang

- [Background](#background)
- [Investigating pertussis cases by
  year](#investigating-pertussis-cases-by-year)
- [A Tale of two vaccines](#a-tale-of-two-vaccines)
- [Exploring CMI-PB data](#exploring-cmi-pb-data)
  - [Joining multiple tables](#joining-multiple-tables)
- [Examine IgG Ab titer levels](#examine-igg-ab-titer-levels)
- [Obtaining CMI-PB RNASeq data](#obtaining-cmi-pb-rnaseq-data)

## Background

Pertussis (more commonly known as whooping cough) is a highly contagious
respiratory disease caused by the bacterium Bordetella pertussis (Figure
1). People of all ages can be infected leading to violent coughing fits.

## Investigating pertussis cases by year

> Q1. Using either the archival file (pertussis.csv)or the most recent
> data on the NNDSS assign the CDC pertussis case number data to a data
> frame called cdc and use ggplot to make a plot of cases numbers over
> time.

``` r
cdc <- read.csv("pertussis.csv")

cdc$Year <- as.numeric(cdc[[1]])
cdc$Cases <- as.numeric(gsub(",", "", cdc[[2]]))

library(ggplot2)

ggplot(cdc) +
  aes(x = Year, y = Cases) +
  geom_point() +
  geom_line() +
  labs(x = "Year", y = "Number of Cases")
```

![](Class19_files/figure-commonmark/unnamed-chunk-1-1.png)

## A Tale of two vaccines

> Q2. Using the ggplot geom_vline() function add lines to your previous
> plot for the 1948 introduction of the wP vaccine (DTP) and the 1992
> switch to aP vaccine (DTaP), along with the roll-out of “booster
> shots” in 2005 (Tdap). See example in the hint below. What do you
> notice?

``` r
ggplot(cdc) +
  aes(x = Year, y = Cases) +
  geom_point() +
  geom_line() +
  geom_vline(xintercept = 1948, lty=2, color = "blue") +
  geom_vline(xintercept = 1992, lty=2, color = "red") +
  geom_vline(xintercept = 2005, lty=2, color = "green") +
  labs(
    title = "Pertussis Cases by Year (1922-2025)",
    x = "Year",
    y = "Number of cases"
  )
```

![](Class19_files/figure-commonmark/unnamed-chunk-2-1.png)

I notice pertussis dropped significantly after the wP vaccine in 1948.
However, the cases began increasing a bit after switching to the aP
vaccine in 1992. The introduction of booster shots in 2005 did not seem
to stop this increase according to the graph.

> Q3. Describe what happened after the introduction of the aP vaccine?
> Do you have a possible explanation for the observed trend?

After the introduction of the aP vaccine, pertussis cases seem to be
increasing. One reason for this may be the fact we have better PCR-based
testing, making it easier for us to detect infections. Another reason
may be that people are becoming more hesitant to take the vaccine.
Another reason could be that the bacteria is evolving and developing
immunity to the vaccine.

## Exploring CMI-PB data

``` r
library(jsonlite)
```

``` r
subject <- read_json("https://www.cmi-pb.org/api/subject", simplifyVector = TRUE) 
```

``` r
head(subject, 3)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset

> Q4. How many aP and wP infancy vaccinated subjects are in the dataset?

``` r
table(subject$infancy_vac)
```

    aP wP 
    87 85 

There are 87 subjects who received the aP infancy vaccination and 85
subjects who received the wP infancy vaccination.

> Q5. How many Male and Female subjects/patients are in the dataset?

``` r
table(subject$biological_sex)
```

    Female   Male 
       112     60 

There are 60 males and 112 females in the dataset.

> Q6. What is the breakdown of race and biological sex (e.g. number of
> Asian females, White males etc…)?

``` r
table(subject$race, subject$biological_sex)
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

The breakdown is shown in the table above.

``` r
library(lubridate)
```

    Attaching package: 'lubridate'

    The following objects are masked from 'package:base':

        date, intersect, setdiff, union

> Q7. Using this approach determine (i) the average age of wP
> individuals, (ii) the average age of aP individuals; and (iii) are
> they significantly different?

``` r
subject$age <- today() - ymd(subject$year_of_birth)
```

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
wp <- subject |> filter(infancy_vac == "wP")

round(summary(time_length(wp$age, "years")))
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      34      36      38      41      59 

1)  The average age of wP individuals is 38.

``` r
ap <- subject |> filter(infancy_vac == "aP")

round(summary(time_length(ap$age, "years")))
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      28      29      29      30      36 

2)  The average age of aP individuals is 29.

``` r
t.test(time_length(ap$age, "years"),
       time_length(wp$age, "years"))
```

        Welch Two Sample t-test

    data:  time_length(ap$age, "years") and time_length(wp$age, "years")
    t = -12.918, df = 104.03, p-value < 2.2e-16
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     -10.094058  -7.407351
    sample estimates:
    mean of x mean of y 
     28.81663  37.56734 

Because p\<0.05, their ages are significantly different.

> Q8. Determine the age of all individuals at time of boost?

``` r
int <- ymd(subject$date_of_boost) - ymd(subject$year_of_birth)
age_at_boost <- time_length(int, "year")
head(age_at_boost)
```

    [1] 30.69678 51.07461 33.77413 28.65982 25.65914 28.77481

These are the ages of all individuals at time of boost.

> Q9. With the help of a faceted boxplot or histogram (see below), do
> you think these two groups are significantly different?

``` r
ggplot(subject) +
  aes(time_length(age, "year"),
      fill=as.factor(infancy_vac)) +
  geom_histogram(show.legend=FALSE) +
  facet_wrap(vars(infancy_vac), nrow=2) +
  xlab("Age in years")
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](Class19_files/figure-commonmark/unnamed-chunk-15-1.png)

These groups are significantly different because the histogram clearly
shows the two groups have different ages and a different distribution
shape.

### Joining multiple tables

``` r
# Complete the API URLs...
specimen <- read_json("https://www.cmi-pb.org/api/specimen", simplifyVector = TRUE)
titer <- read_json("https://www.cmi-pb.org/api/plasma_ab_titer", simplifyVector = TRUE)
```

> Q10. Complete the code to join specimen and subject tables to make a
> new merged data frame containing all specimen records along with their
> associated subject details:

``` r
meta <- inner_join(specimen, subject)
```

    Joining with `by = join_by(subject_id)`

``` r
dim(meta)
```

    [1] 1503   14

``` r
head(meta)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             1         Blood     2          wP         Female
    3                             3         Blood     3          wP         Female
    4                             7         Blood     4          wP         Female
    5                            14         Blood     5          wP         Female
    6                            30         Blood     6          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    5 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    6 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
             age
    1 14946 days
    2 14946 days
    3 14946 days
    4 14946 days
    5 14946 days
    6 14946 days

> Q11. Now using the same procedure join meta with titer data so we can
> further analyze this data in terms of time of visit aP/wP, male/female
> etc.

``` r
abdata <- inner_join(titer, meta)
```

    Joining with `by = join_by(specimen_id)`

``` r
dim(abdata)
```

    [1] 52576    21

> Q12. How many specimens (i.e. entries in abdata) do we have for each
> isotype?

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  5389 10117 10124 10124 10124 

This is how many specimins we have for each isotype.

> Q12. What are the different \$dataset values in Abdata and what do you
> notice about the number of rows for the most “recent” dataset.

``` r
table(abdata$dataset)
```

    2020_dataset 2021_dataset 2022_dataset 2023_dataset 
           31520         8085         7301         5670 

These are the different \$dataset values. I notice the most recent
dataset has fewer rows than the previous years.

## Examine IgG Ab titer levels

Now using our joined/merged/linked abdata dataset filter() for IgG
isotype.

``` r
igg <- abdata |> filter(isotype == "IgG")
head(igg)
```

      specimen_id isotype is_antigen_specific antigen        MFI MFI_normalised
    1           1     IgG                TRUE      PT   68.56614       3.736992
    2           1     IgG                TRUE     PRN  332.12718       2.602350
    3           1     IgG                TRUE     FHA 1887.12263      34.050956
    4          19     IgG                TRUE      PT   20.11607       1.096366
    5          19     IgG                TRUE     PRN  976.67419       7.652635
    6          19     IgG                TRUE     FHA   60.76626       1.096457
       unit lower_limit_of_detection subject_id actual_day_relative_to_boost
    1 IU/ML                 0.530000          1                           -3
    2 IU/ML                 6.205949          1                           -3
    3 IU/ML                 4.679535          1                           -3
    4 IU/ML                 0.530000          3                           -3
    5 IU/ML                 6.205949          3                           -3
    6 IU/ML                 4.679535          3                           -3
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             0         Blood     1          wP         Female
    3                             0         Blood     1          wP         Female
    4                             0         Blood     1          wP         Female
    5                             0         Blood     1          wP         Female
    6                             0         Blood     1          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4                Unknown White    1983-01-01    2016-10-10 2020_dataset
    5                Unknown White    1983-01-01    2016-10-10 2020_dataset
    6                Unknown White    1983-01-01    2016-10-10 2020_dataset
             age
    1 14946 days
    2 14946 days
    3 14946 days
    4 16042 days
    5 16042 days
    6 16042 days

> Q13. Complete the following code to make a summary boxplot of Ab titer
> levels (MFI) for all antigens:

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot() +
  xlim(0,75) +
  facet_wrap(vars(visit), nrow=2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class19_files/figure-commonmark/unnamed-chunk-22-1.png)

> Q14. What antigens show differences in the level of IgG antibody
> titers recognizing them over time? Why these and not others?

The antigens PT, FIM2/3, PRN, and FHA show differences in the level of
igG antibody titers recognizing them over time. These antigens show
changes because they are components of the pertussis vaccine and they
trigger an immune response. Other antigens, like OVA, do not show the
same changes because they are not used in the pertussis vaccine.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  facet_wrap(vars(visit), nrow=2) +
  xlim(0,75) +
  theme_bw()
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class19_files/figure-commonmark/unnamed-chunk-23-1.png)

``` r
igg |>
ggplot() +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  xlim(0,75) +
  facet_wrap(vars(infancy_vac, visit), nrow=2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class19_files/figure-commonmark/unnamed-chunk-24-1.png)

> Q15. Filter to pull out only two specific antigens for analysis and
> create a boxplot for each. You can chose any you like. Below I picked
> a “control” antigen (“OVA”, that is not in our vaccines) and a clear
> antigen of interest (“FIM2/3”, one of the key virulence factors
> produced by the bacterium B. pertussis).

``` r
igg |>
  filter(antigen %in% c("FIM2/3", "OVA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
  aes(x = MFI_normalised,
      y = antigen,
      col = antigen) +
  geom_boxplot(show.legend = FALSE) +
  facet_wrap(vars(visit), nrow = 2) +
  theme_bw()
```

![](Class19_files/figure-commonmark/unnamed-chunk-25-1.png)

> Q16. What do you notice about these two antigens time courses? What
> other antigens follow this trend of FIM2/3 and why?

I notice FIM2/3 antibody levels rise and then fall, while OVA levels
stay about the same. PT, FHA, and PRN show a similar pattern as FIM2/3
because they are also included in the vaccine.

> Q17. Do you see any clear difference in aP vs. wP responses?

There isn’t any clear difference between the aP and wP responses. Both
of their groups show similar increases and decreases in IgG antibody
levels after vaccination.

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point() +
    geom_line() +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
  labs(title="2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](Class19_files/figure-commonmark/unnamed-chunk-26-1.png)

## Obtaining CMI-PB RNASeq data

``` r
url <- "https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7"

rna <- read_json(url, simplifyVector = TRUE) 
```

``` r
#meta <- inner_join(specimen, subject)
ssrna <- inner_join(rna, meta)
```

    Joining with `by = join_by(specimen_id)`

> Q18. Make a plot of the time course of gene expression for IGHG1 gene
> (i.e. a plot of visit vs. tpm).

``` r
ggplot(ssrna) +
  aes(visit, tpm, group = subject_id) +
  geom_point() +
  geom_line(alpha = 0.2)
```

![](Class19_files/figure-commonmark/unnamed-chunk-29-1.png)

> Q19.: Change your last plot to use x axis of
> planned_day_relative_to_boost and filter to include only days less
> than 100. What do you notice about the expression of this gene
> (i.e. when is it at it’s maximum level)?

``` r
ssrna |>
  filter(planned_day_relative_to_boost < 100) |>
  ggplot() +
  aes(planned_day_relative_to_boost, tpm, group = subject_id) +
  geom_point() +
  geom_line(alpha = 0.2)
```

![](Class19_files/figure-commonmark/unnamed-chunk-30-1.png)

I notice IGHG1 expression usually peaks around day 7 and decreases after
that.

> Q20. Does this pattern in time match the trend of antibody titer data?
> If not, why not? What peaks first gene expression or antibody levels?

No, IGHG1 gene expression peaks first. This is because our body needs
time to produce antibodies after the gene is expressed.
