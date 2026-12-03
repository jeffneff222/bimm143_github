---
title: "Class 6: R functions"
author: "Jesse (911)"
format:
  html:
    embed-resources: true
  pdf: default
toc: true
---

# Class 6: R functions
Jesse (911)

- [Background](#background)
- [A first function](#a-first-function)
- [Generate a DNA function](#generate-a-dna-function)
- [A new generate protein function](#a-new-generate-protein-function)

## Background

All functions in R have at least 3 things:

- a *name* (we pick that and use it to call the function)
- input *arguments* (one or more comma separated inputs that go inside
  the brackets when we call the function)
- the *body* (the lines of R code that do the work of the function)

## A first function

Here we will create a function `add()` to add numbers together.

> **Q1a.** Your first version of the function should add two input
> numbers together. For example, add(4, 7) should return 11. \[1 pt\]

``` r
add <- function(x,y=0){
x+y
}
```

Let’s test our new function

``` r
add(1,100)
```

    [1] 101

How about:

``` r
add(10)
```

    [1] 10

``` r
add <- function (x, y=0, z=0){
  x+y+z
}
```

``` r
add(10, 10, 100)
```

    [1] 120

> **Q1b.** For you second version, adapt your first function so it can
> take a single input vector or two inputs as before. For example,
> add(4, 7) and add( c(4,7,10) ). \[1 pt\]

``` r
add <- function (x, y=0, z=0){
  sum(x,y,z)
}
```

``` r
add( c(4,7,10))
```

    [1] 21

``` r
add(4,7)
```

    [1] 11

> **Q1c** Finally, on your own (outside of class) create a third version
> of your function that can add any number of inputs that the user
> provides. For example, add(1, 2, 3, -4) should return 2. Hint: explore
> the … (dots) argument or the base R function sum(). \[2 pts\]

For homework!

``` r
add <- function (x, y=0, z=0,...){
  sum(x,y,z,...)
}
```

``` r
add(1,2,3, -4)
```

    [1] 2

## Generate a DNA function

Write a function generate_dna() that returns a random DNA sequence of a
length specified by the user.

> **Q2a.** Your first version should return a multi-element vector of
> single character nucleotides. For example `generate_dna(6)` might
> return “A”, “T”, “T”, “G”, “A”, “C”. \[1 pt\]

Useful base R functions that you may (or may not) find useful for this
lab include: `sample()`, `paste()`, `paste0()`, `if()`, `for()`,
`sapply()`, `nchar()`, and `cat()`.

The `sample()` function looks useful. There are two **required
arguments** (i.e. inputs I must give that don’t have a default value)

``` r
sample(x=1:10, size=4)
```

    [1] 9 3 7 4

We can use this with “A” “C” “G” and “T” as input x to make random
nucleotide sequences:

``` r
sample(c("A","T","C","G"), size=15, replace=TRUE)
```

     [1] "A" "A" "C" "A" "A" "C" "T" "G" "G" "T" "A" "A" "T" "A" "A"

Cool! We have a workings snipet of code that does something useful! This
can serve as the “body” of our first `generate_dna()` function.

``` r
generate_dna <- function(len){
  sample(c("A","T","C","G"), size=len, replace=TRUE)
}
```

``` r
generate_dna(6)
```

    [1] "C" "A" "T" "G" "T" "G"

> **Q2b.** Your second version should optionally be able to return
> either a multi-element vector of single character nucleotides (as
> before) or a single character string (not a vector of single letters
> but a singe vector of multiple letters). For example “AAGGCTG”. \[1
> pt\]

The functions `paste()`, `paste0()` and `if()` might be useful here…

``` r
paste(c("A","C","A"), collapse="")
```

    [1] "ACA"

``` r
flag <-FALSE
if (flag){
  cat("Look at me! We are in here")
} else{
  cat("N0oooooo!")
}
```

    N0oooooo!

Let’s combine these two things into our new improved function:

``` r
generate_dna <- function(len, collapse=FALSE){
# Multi-element nucleotide vector
s<-sample(c("A","T","C","G"), size=len, replace=TRUE)

# Make a single element vector
if(collapse){ 
  s <- paste(s,collapse="")
  #cat("You picked TRUE!!!")
}
return(s)
}
```

``` r
generate_dna(6, collapse=F)
```

    [1] "T" "T" "T" "A" "G" "G"

``` r
generate_dna(6, collapse=T)
```

    [1] "CGGCGC"

``` r
generate_dna(6)
```

    [1] "A" "T" "A" "G" "A" "A"

> **Q2c:**Finally, create a final version of your function that prints
> out a FASTA format sequence with an id line indicating the sequence
> length.

``` r
len <-90
paste(">length",len, sep="")
```

    [1] ">length90"

``` r
generate_dna <- function(len, fasta=FALSE){
# Multi-element nucleotide vector
s<-sample(c("A","T","C","G"), size=len, replace=TRUE)

if(fasta){ 
  # Make a single element vector
  s <- paste(s,collapse="")
  
  ## Add a Fasta >id line
  id <- paste("length", len, sep="")
  s <- paste(id, s, sep="\n")
  cat(s)
}
return(s)
}
```

``` r
x <- generate_dna(10, fasta=T)
```

    length10
    AAGCCAATTG

``` r
x
```

    [1] "length10\nAAGCCAATTG"

## A new generate protein function

> **Q3.** Write a function generate_protein() that returns a random
> peptide/protein sequence of a length specified by the user. For
> example generate_protein(6) might return “WQRTAG”.

``` r
generate_protein <- function(len, fasta=FALSE){
#from page 1 of the lab sheet. This creates a vector of the 20 amino acids.
  aa <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M", "F", "P", "S",
"T", "W", "Y", "V")
#this randomly selects amino acids
  protein<-sample(x=aa, size=len, replace=TRUE)


if(fasta){ 
  # combine amino acids into a single string
  protein <- paste(protein,collapse="")
  
  ##create FASTA header with sequence length
  id <- paste(">len", len, sep="")
  protein <- paste(id, protein, sep="\n")
  #print protein sequence in the FASTA format
  cat(protein, "\n", "\n")
}
return(protein)
}
```

``` r
x <- generate_protein(6, fasta=TRUE)
```

    >len6
    QIHWNV 
     

> **Q4.** Adapt and use your generate_protein() function to generate a
> series of random protein sequences ranging from 6 to 13 amino acids in
> length (one sequence per length). Take advantage of the base R
> function for() or sapply() so that you do not have to call
> generate_protein() eight times by hand.

``` r
x<-generate_protein(6, fasta=T)
```

    >len6
    PHWFAF 
     

``` r
x<-generate_protein(7, fasta=T)
```

    >len7
    FHVNLQW 
     

``` r
x<-generate_protein(8, fasta=T)
```

    >len8
    VQKRYVLQ 
     

``` r
x<-generate_protein(9, fasta=T)
```

    >len9
    TLPSIRYKT 
     

``` r
x<-generate_protein(10, fasta=T)
```

    >len10
    NAFKIRICLK 
     

``` r
x<-generate_protein(11, fasta=T)
```

    >len11
    LNVFRQKPGLQ 
     

``` r
x<-generate_protein(12, fasta=T)
```

    >len12
    RGQQQIWFRLEN 
     

``` r
x<-generate_protein(13, fasta=T)
```

    >len13
    NWPVKLQICNVMN 
     

We can do this with a `for()` loop.

``` r
for(i in 1:10){
  cat(i, "\n")
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

``` r
for(len in 6:13){
  #cat("length =", len, "\n")
  x <- generate_protein(len, fasta=T)
}
```

    >len6
    TLFGTG 
     
    >len7
    GNYMNIQ 
     
    >len8
    YVWQKCSC 
     
    >len9
    NTDVPACGG 
     
    >len10
    TEVAWNLISY 
     
    >len11
    DMGVWEEHKMS 
     
    >len12
    VNCDYQWNWAMY 
     
    >len13
    QCHGSTGLKMQGC 
     

``` r
sapply(6:13, generate_protein, fasta=T)
```

    >len6
    QAEFSV 
     
    >len7
    LERCPET 
     
    >len8
    DFQCHVTR 
     
    >len9
    KTRPQKYKV 
     
    >len10
    CAYLGMPDFC 
     
    >len11
    HEHNQAIYDDR 
     
    >len12
    FGKVLDPTWYDA 
     
    >len13
    ILCPCFNFIFCPF 
     

    [1] ">len6\nQAEFSV"         ">len7\nLERCPET"        ">len8\nDFQCHVTR"      
    [4] ">len9\nKTRPQKYKV"      ">len10\nCAYLGMPDFC"    ">len11\nHEHNQAIYDDR"  
    [7] ">len12\nFGKVLDPTWYDA"  ">len13\nILCPCFNFIFCPF"

**Be sure to format your results in FASTA format ready to paste or
upload as a query to NCBI Blastp.**

> **Q5.** Take your FASTA-formatted peptides from Q4 and run them as a
> single BLASTp search against the Non-redundant protein sequences (nr)
> database at https://blast.ncbi.nlm.nih.gov/.

| Length | %cov | %ide  | Unique( Y/N ) |
|--------|------|-------|---------------|
| 6      | 100  | 100   | N             |
| 7      | 100  | 100   | N             |
| 8      | 100  | 100   | N             |
| 9      | 100  | 88.89 | Y             |
| 10     | 90   | 88.89 | Y             |
| 11     | 91   | 90.91 | Y             |
| 12     | 100  | 83.33 | Y             |
| 13     | 77   | 71.43 | Y             |

> **Q5a** At which sequence length do your randomly generated peptides
> start to look “unique in nature” (i.e. no 100% coverage + 100%
> identity hit)?

At a sequence length of 9, my randomly generated peptides start looking
unique in nature because starting from this length, they no longer have
100% coverage + 100% identity.

> **Q5b** Speculate why very short random peptides are almost always
> found in nr, while longer ones typically are not. Your answer should
> refer both to the size of the sequence space (20𝐿 for a peptide of
> length 𝐿) and to the size of the known protein universe.

Each time a peptide increases in length by 1 amino acid, the number of
possible peptides of that same length increases by 20. For example,
there are 5^20 possible peptides that are 5 amino acids long, but 9^20
possible peptides that are 9 amino acids long. The size of the known
protein universe is large, and compared to the number of possible
peptides for a shorter sequence, it is usually enough to find a match.
However, the size of the known protein universe is a lot smaller
compared to the number of possible sequences for a longer chain, so
there typically isn’t a match.

> **Q6** In 3–6 sentences total and using your Q5 data and the reasoning
> from Q5b, what do you think this minimum length is and why might it be
> a bad design choice for the immune system to present very short
> peptides?

I think the minimum length is 9 amino acids because that is when
peptides are very likely to be unique according to my Q5 data. When
peptides are 9 amino acids long, there are 9^20 possible peptides of
that same length, so the chances of having another peptide with the same
sequence is extremely low. It would be a bad design choice for the
immune system to present very short peptides because short peptides have
less variablity than longer peptides. This would make it more likely for
foreign pathogens to present the same peptides as our cells, making them
undetectable to our immune system.
