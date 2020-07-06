# Overview
This tutorial includes step-by-step instructions on identifying functional motifs for differential sites from high-throughput sequencing data. The workflow described here can be applied to any type of sequencing data, depending on the biological question you would like to answer and the epigenomic feature you are studying (transcription factor binding, chromatin accessibility, histone modification, etc.). 

The following example replicates a piece of Figure 3B of our paper for C/EBPb binding sites identified from ChIP-seq experiments in different mouse strains. Here is the total analysis. We will go through each step in the subsequent sections.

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
In this example, you can directly download C/EBPb binding sites identified from ChIP-seq data. These binding sites were reproducible regions across duplicates identified using [HOMER peak caller](http://homer.ucsd.edu/homer/ngs/peaks.html) and [IDR](https://github.com/nboley/idr). The IDR software will output reproducible regions in a BED file. For more information on how these regions were obtained, please refer to our [paper](https://doi.org/10.1101/2020.01.30.925917). 
```bash
#from C57BL/6J mouse
wget http://homer.ucsd.edu/zeyang/maggie/mouse-macrophages-LDTF/CEBPB/C57Bl6_CEBPB_notx_idr.bed
#from BALB/cJ mouse
wget http://homer.ucsd.edu/zeyang/maggie/mouse-macrophages-LDTF/CEBPB/BALBC_CEBPB_notx_idr.bed
```

# Step 2: Find the differential regions
We provide a script to find the regions that are only identified in one sample and not in the other. You may also use [bedtools intersect](https://bedtools.readthedocs.io/en/latest/content/tools/intersect.html) or [HOMER mergePeaks](http://homer.ucsd.edu/homer/ngs/mergePeaks.html) plus a little bit post-processing to achieve the same goal. 
```bash
python find_differential.py \
-i1 BALBC_CEBPB_notx_idr.bed \
-i2 C57Bl6_CEBPB_notx_idr.bed \
-c 800 \
--format peak \
-o1 BALBC_CEBPB_notx_spec_C57Bl6.txt \
-o2 C57Bl6_CEBPB_notx_spec_BALBC.txt
```
Here, we input a BED file of each strain and obtain files in the format of [HOMER peak file](http://homer.ucsd.edu/homer/ngs/peaks.html) that includes the differential regions of both strains. This script also allows the output in a BED file, but to facilitate the sequence extraction in **step 3**, we need the format to be HOMER peak file. 

# Step 3: Extract sequences from respective genomes
Since two mouse strains have different genomes, we need to obtain sequences from their respective genomes for the differential regions obtained from **step 2**. Here, we use [MMARGE](https://github.com/vlink/marge) ([PMID: 29893919](https://pubmed.ncbi.nlm.nih.gov/29893919/)) to store the lift-over coordinates from BALB/cJ genome to C57BL/6J genome (i.e., mm10 genome). This tool additionally provides a function for shifting mapped data from another genome to the reference genome, which makes a comparative analysis easier. The BALB/cJ genome used in this example was prepared following the pipeline suggested in [MMARGE documentation](https://github.com/vlink/marge/blob/master/MMARGE_documentation.pdf) **Section 6.1.2-6.1.4**. 

_Side note: the C/EBPb ChIP-seq data downloaded in **step 1** were processed following the pipeline in **Section 6.1.5-6.1.7** except that we used a combination of HOMER and IDR to call peaks instead of using HOMER default settings alone._

To extract sequences from both C57BL/6J and BALB/cJ genome, we use `MMARGE.pl extract_sequences`:
```bash
wget 
MMARGE.pl extract_sequences -ind BALBC -file BALBC_notx_CEBPB_spec_C57Bl6.txt -data_dir . -output BALBC_notx_CEBPB_spec_C57Bl6_ref.fa #BALB/cJ-specific regions from BALB/cJ genome
MMARGE.pl extract_sequences -ind C57Bl6 -file BALBC_notx_CEBPB_spec_C57Bl6.txt -data_dir . -output BALBC_notx_CEBPB_spec_C57Bl6_mut.fa #BALB/cJ-specific regions from C57BL/6J genome
MMARGE.pl extract_sequences -ind C57Bl6 -file C57Bl6_notx_CEBPB_spec_BALBC.txt -data_dir . -output C57Bl6_notx_CEBPB_spec_BALBC_ref.fa #C57BL/6J-specific regions from C57BL/6J genome
MMARGE.pl extract_sequences -ind BALBC -file C57Bl6_notx_CEBPB_spec_BALBC.txt -data_dir . -output C57Bl6_notx_CEBPB_spec_BALBC_mut.fa #C57BL/6J-specific regions from BALB/cJ genome
```
# Step 4: Run MAGGIE
Finally, run maggie_fasta_input.py for FASTA file as the input format.
```bash
python maggie_fasta_input.py \
BALBC_notx_CEBPB_spec_C57Bl6_ref.fa,C57Bl6_notx_CEBPB_spec_BALBC_ref.fa \
BALBC_notx_CEBPB_spec_C57Bl6_mut.fa,C57Bl6_notx_CEBPB_spec_BALBC_mut.fa \
-o ./maggie_output/ \
-p 8
```
The output files from this script are similar to those from `maggie_vcf_input.py` that are summarized [here](https://github.com/zeyang-shen/maggie/wiki/Discover-TF-binding-motifs-affected-by-QTLs#output-files). 
