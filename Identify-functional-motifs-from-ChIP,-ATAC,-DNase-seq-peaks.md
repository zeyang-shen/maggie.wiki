# Overview
This tutorial includes step-by-step instructions on identifying functional motifs for differential sites from high-throughput sequencing data. The workflow described here can be applied to any type of sequencing data, including but not limited to ChIP-seq, ATAC-seq, and DNase-seq, depending on the biological question you would like to answer and the epigenomic feature you are studying (transcription factor binding, chromatin accessibility, histone modification, etc.). 

The following example is for C/EBPb binding sites identified from ChIP-seq experiments in different mouse strains. Here is the total analysis. We will go through each step in the subsequent sections.

```bash
#Obtain or download C/EBPb binding sites
wget  #from C57BL/6J mouse
wget  #from BALB/cJ mouse

#Find differential binding sites
bedtools intersect -a query.bed -b d1.bed -sorted -v > 
bedtools intersect -a d1.bed -b query.bed -sorted -v > 

#Extract DNA sequences of differential binding sites using MMARGE


#Run MAGGIE


```

# Step 1: Obtain regions associated with the epigenomic feature of interest
For this example, you can download C/EBPb binding sites identified from ChIP-seq data using [HOMER peak caller](http://homer.ucsd.edu/homer/ngs/peaks.html) and [IDR](https://github.com/nboley/idr) for reproducible peaks across duplicates.
```bash
wget 
```
The IDR software outputs regions in a BED file. For more information on how to obtain IDR regions, please refer to the original [paper](https://doi.org/10.1101/2020.01.30.925917). 

# Step 2: Find the differential regions

```bash

```