# Class 11: AlphaFold analysis
Jesse Yang

## Background

We ran 3 AlphaFold 2 predictions,

- HIV-PR_monomer
- HIV-PR_dimer
- My find-a-gene protein sequence

Here we analyze the resulting models and make some diagnostic plots that
inform on model realibility

## 1. HIV-PR Monomer

### Read the 5 AF models

``` r
list.files(path="HIV_monomer_94b5b/",
           full.names = T,
           pattern=".pdb")
```

    [1] "HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb"
    [5] "HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"

``` r
pdb_files <- list.files(path="HIV_monomer_94b5b/",
           full.names = T,
           pattern=".pdb")
```

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: HIV_monomer_94b5b//HIV_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

### RMSD

Calculate the RMSD of all models to each other (i.e. pairwise RMSD)

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 99 non NA positions

``` r
range(rd)
```

    [1] 0.000 1.232

and make a heatmap display

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class_11_files/figure-commonmark/unnamed-chunk-5-1.png)

### RMSF

Calculate RMSF- how far apart each amino-acid is across all 5 AlphaFold
models.

``` r
rf <- rmsf(pdbs$xyz)
plot.bio3d(rf)
```

![](Class_11_files/figure-commonmark/unnamed-chunk-6-1.png)

### Residue conservation

Read the Af MSA

``` r
aln_file <- list.files(path="HIV_monomer_94b5b",
                       pattern=".a3m$",
                        full.names = TRUE)
#aln_file

aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the conserv()
function.

``` r
sim <- conserv(aln)
```

Plot this conservation result

``` r
plotb3(sim, typ="h")
```

![](Class_11_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
con <- consensus(aln, cutoff = 0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

For a final visualization of these functionally important sites we can
map this conservation score to the Occupancy column of a PDB file for
viewing in molecular viewer programs such as Mol\*, PyMol, VMD, chimera
etc.

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(sim[1:99], m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

### AF scores (plDDT & PAE score plots)

The pLDDT scores are stored in the PDB models “B-Factor” col and in a
seperate JSON format file in the results directory. We can use either:

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2)
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
```

![](Class_11_files/figure-commonmark/unnamed-chunk-12-1.png)

``` r
#plot(m1.pdb$atom$b[m1.pdb$calpha], typ="h")
```

## 2. HIV-PR Dimer

### Read the AF models

``` r
pdb_files2 <- list.files(path="HIV_dimer_23119/",
           full.names = T,
           pattern=".pdb")

pdbs2 <- pdbaln(pdb_files2, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb
    HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb
    HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb
    HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb
    HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb 
    pdb/seq: 3   name: HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb 
    pdb/seq: 4   name: HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb 
    pdb/seq: 5   name: HIV_dimer_23119//HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb 

### RMSD

Calculate the RMSD of all models to each other (i.e. pairwise RMSD)

``` r
rd2 <- rmsd(pdbs2, fit=T)
```

    Warning in rmsd(pdbs2, fit = T): No indices provided, using the 198 non NA positions

``` r
range(rd2)
```

    [1]  0.000 13.686

and make a heatmap display

``` r
colnames(rd2) <- paste0("m",1:5)
rownames(rd2) <- paste0("m",1:5)
pheatmap(rd2)
```

![](Class_11_files/figure-commonmark/unnamed-chunk-15-1.png)

### RMSF

Calculate RMSF- how far apart each amino-acid is across all 5 AlphaFold
models.

``` r
rf2 <- rmsf(pdbs2$xyz)
plot.bio3d(rf2)
```

![](Class_11_files/figure-commonmark/unnamed-chunk-16-1.png)

### Residue Conservation

Read the Af MSA

``` r
aln_file2 <- list.files(path="HIV_dimer_23119",
                       pattern=".a3m$",
                        full.names = TRUE)
#aln_file

aln2 <- read.fasta(aln_file2[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"
    [2] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the conserv()
function.

``` r
sim2 <- conserv(aln2)
```

Plot this conservation result

``` r
plotb3(sim2, typ="h")
```

![](Class_11_files/figure-commonmark/unnamed-chunk-19-1.png)

``` r
con2 <- consensus(aln2, cutoff = 0.9)
con2$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

For a final visualization of these functionally important sites we can
map this conservation score to the Occupancy column of a PDB file for
viewing in molecular viewer programs such as Mol\*, PyMol, VMD, chimera
etc.

``` r
m2.pdb <- read.pdb(pdb_files2[1])
occ2 <- vec2resno(c(sim[1:99], sim[1:99]), m2.pdb$atom$resno)
write.pdb(m2.pdb, o=occ2, file="m2_conserv.pdb")
```

### AF scores (plDDT & PAE score plots)

The pLDDT scores are stored in the PDB models “B-Factor” col and in a
seperate JSON format file in the results directory. We can use either:

``` r
plotb3(pdbs2$b[1,], typ="l", lwd=2)
points(pdbs2$b[2,], typ="l", col="red")
points(pdbs2$b[3,], typ="l", col="blue")
points(pdbs2$b[4,], typ="l", col="darkgreen")
points(pdbs2$b[5,], typ="l", col="orange")

abline(v=100, col="gray")
```

![](Class_11_files/figure-commonmark/unnamed-chunk-22-1.png)

## 3. My Find-A-Gene Sequence

### Read the AF models

``` r
pdb_files3 <- list.files(path="My_Sequence_f67bf/",
           full.names = T,
           pattern=".pdb")

pdbs3 <- pdbaln(pdb_files3, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    My_Sequence_f67bf//My_Sequence_f67bf_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb
    My_Sequence_f67bf//My_Sequence_f67bf_unrelaxed_rank_002_alphafold2_ptm_model_4_seed_000.pdb
    My_Sequence_f67bf//My_Sequence_f67bf_unrelaxed_rank_003_alphafold2_ptm_model_5_seed_000.pdb
    My_Sequence_f67bf//My_Sequence_f67bf_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb
    My_Sequence_f67bf//My_Sequence_f67bf_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: My_Sequence_f67bf//My_Sequence_f67bf_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 2   name: My_Sequence_f67bf//My_Sequence_f67bf_unrelaxed_rank_002_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 3   name: My_Sequence_f67bf//My_Sequence_f67bf_unrelaxed_rank_003_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 4   name: My_Sequence_f67bf//My_Sequence_f67bf_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb 
    pdb/seq: 5   name: My_Sequence_f67bf//My_Sequence_f67bf_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb 

### RMSD

Calculate the RMSD of all models to each other (i.e. pairwise RMSD)

``` r
rd3 <- rmsd(pdbs3, fit=T)
```

    Warning in rmsd(pdbs3, fit = T): No indices provided, using the 127 non NA positions

``` r
range(rd3)
```

    [1] 0.000 2.221

and make a heatmap display

``` r
colnames(rd3) <- paste0("m",1:5)
rownames(rd3) <- paste0("m",1:5)
pheatmap(rd3)
```

![](Class_11_files/figure-commonmark/unnamed-chunk-25-1.png)

### RMSF

Calculate RMSF- how far apart each amino-acid is across all 5 AlphaFold
models.

``` r
rf3 <- rmsf(pdbs3$xyz)
plot.bio3d(rf3)
```

![](Class_11_files/figure-commonmark/unnamed-chunk-26-1.png)

### Residue conservation

Read the Af MSA

``` r
aln_file3 <- list.files(path="My_Sequence_f67bf",
                       pattern=".a3m$",
                        full.names = TRUE)
#aln_file

aln3 <- read.fasta(aln_file3[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the conserv()
function.

``` r
sim3 <- conserv(aln3)
```

Plot this conservation result

``` r
plotb3(sim3, typ="h")
```

![](Class_11_files/figure-commonmark/unnamed-chunk-29-1.png)

``` r
con3 <- consensus(aln3, cutoff = 0.9)
con3$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [145] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [163] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"

For a final visualization of these functionally important sites we can
map this conservation score to the Occupancy column of a PDB file for
viewing in molecular viewer programs such as Mol\*, PyMol, VMD, chimera
etc.

``` r
m3.pdb <- read.pdb(pdb_files3[1])
occ3 <- vec2resno(sim[1:127], m3.pdb$atom$resno)
write.pdb(m3.pdb, o=occ3, file="m3_conserv.pdb")
```

### AF scores (plDDT & PAE score plots)

The pLDDT scores are stored in the PDB models “B-Factor” col and in a
seperate JSON format file in the results directory. We can use either:

``` r
plotb3(pdbs3$b[1,], typ="l", lwd=2)
points(pdbs3$b[2,], typ="l", col="red")
points(pdbs3$b[3,], typ="l", col="blue")
points(pdbs3$b[4,], typ="l", col="darkgreen")
points(pdbs3$b[5,], typ="l", col="orange")
```

![](Class_11_files/figure-commonmark/unnamed-chunk-32-1.png)
