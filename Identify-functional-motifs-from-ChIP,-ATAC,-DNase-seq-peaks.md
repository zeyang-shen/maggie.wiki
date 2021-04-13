# Overview
This tutorial includes step-by-step instructions on identifying functional motifs for differential sites from high-throughput sequencing data. The workflow described here can be applied to any type of sequencing data (ChIP-, ATAC-, DNase-seq, etc.), depending on the biological question you would like to answer and the epigenomic feature you are studying (transcription factor binding, chromatin accessibility, histone modification, etc.). 

The following example replicates a piece of Figure 3B of our paper for C/EBPb binding sites identified from ChIP-seq experiments in macrophages of different mouse strains. Here is the total analysis. The python scripts used in this tutorial can be found in the [**bin**](https://github.com/zeyang-shen/maggie/tree/master/bin) folder. We will go through each step in the subsequent sections.

```bash
#Obtain or download C/EBPb binding sites
wget http://homer.ucsd.edu/zeyang/maggie/mouse-macrophages-LDTF/CEBPB/C57BL6_CEBPB_notx_idr.bed #from C57BL/6J mouse
wget http://homer.ucsd.edu/zeyang/maggie/mouse-macrophages-LDTF/CEBPB/BALBC_CEBPB_notx_idr.bed #from BALB/cJ mouse

#Find differential binding sites
python find_differential.py \
-i1 BALBC_CEBPB_notx_idr.bed \
-i2 C57BL6_CEBPB_notx_idr.bed \
-o1 BALBC_spec_C57BL6.txt \
-o2 C57BL6_spec_BALBC.txt \
--format peak

#Extract DNA sequences of differential binding sites using MMARGE
wget http://homer.ucsd.edu/zeyang/maggie/genomes/C57BL6.tar.gz #download prepared files for C57BL/6J genome
wget http://homer.ucsd.edu/zeyang/maggie/genomes/BALBC.tar.gz #download prepared files for BALB/cJ genome
tar -xzf C57BL6.tar.gz #decompress files
tar -xzf BALBC.tar.gz

MMARGE.pl extract_sequences -ind BALBC -file BALBC_spec_C57BL6.txt -data_dir . -output BALBC_spec_C57BL6_ref.fa #extract positive sequences for BALB/cJ-specific regions
MMARGE.pl extract_sequences -ind C57BL6 -file BALBC_spec_C57BL6.txt -data_dir . -output BALBC_spec_C57BL6_mut.fa #extract negative sequences for BALB/cJ-specific regions
MMARGE.pl extract_sequences -ind C57BL6 -file C57BL6_spec_BALBC.txt -data_dir . -output C57BL6_spec_BALBC_ref.fa #extract positive sequences for C57BL/6J-specific regions
MMARGE.pl extract_sequences -ind BALBC -file C57BL6_spec_BALBC.txt -data_dir . -output C57BL6_spec_BALBC_mut.fa #extract negative sequences for C57BL/6J-specific regions

#Run MAGGIE
python maggie_fasta_input.py \
BALBC_spec_C57BL6_ref.fa,C57BL6_spec_BALBC_ref.fa \
BALBC_spec_C57BL6_mut.fa,C57BL6_spec_BALBC_mut.fa \
-o ./maggie_output/ \
-p 8
```

# Step 1: Obtain regions associated with the epigenomic feature of interest
In this example, you can directly download C/EBPb binding sites identified from ChIP-seq data. These binding sites were reproducible regions across duplicates called from [HOMER peak caller](http://homer.ucsd.edu/homer/ngs/peaks.html) and [IDR](https://github.com/nboley/idr). The IDR software will output reproducible regions in a BED file. For more information on how these regions were obtained, please refer to our [paper](https://doi.org/10.1101/2020.01.30.925917). 
```bash
#from C57BL/6J mouse
wget http://homer.ucsd.edu/zeyang/maggie/mouse-macrophages-LDTF/CEBPB/C57BL6_CEBPB_notx_idr.bed
#from BALB/cJ mouse
wget http://homer.ucsd.edu/zeyang/maggie/mouse-macrophages-LDTF/CEBPB/BALBC_CEBPB_notx_idr.bed
```

# Step 2: Find the differential regions
We provide a script to find the regions that are only identified in one sample and not in the other. You may also use [bedtools intersect](https://bedtools.readthedocs.io/en/latest/content/tools/intersect.html) or [HOMER mergePeaks](http://homer.ucsd.edu/homer/ngs/mergePeaks.html) plus a little post-processing to achieve the same goal. _**Note: the current version of the script can be slow for a large number of input regions. We recommend using one of the alternative tools above for this step if the input regions are over 40,000. We will update our script soon for better performance!**_
```bash
python find_differential.py \
-i1 BALBC_CEBPB_notx_idr.bed \
-i2 C57BL6_CEBPB_notx_idr.bed \
-o1 BALBC_spec_C57BL6.txt \
-o2 C57BL6_spec_BALBC.txt \
--format peak
```
This script takes in all the regions of each comparative sample in a BED file and outputs differential regions of each sample in a separate file in the format of [HOMER peak file](http://homer.ucsd.edu/homer/ngs/peaks.html). `BALBC_spec_C57BL6.txt` and `C57BL6_spec_BALBC.txt` store the sites specific to BALB/cJ and C57BL/6J, respectively. You can also specify `--format bed` to output in BED format, but to facilitate the sequence extraction in **step 3**, we need the format to be HOMER peak file here. 

# Step 3: Extract sequences from respective genomes
Since two mouse strains have different genomes, we need to obtain sequences from their respective genomes for the differential regions. Here, we use MMARGE ([GitHub repo](https://github.com/vlink/marge); [PMID: 29893919](https://pubmed.ncbi.nlm.nih.gov/29893919/)) to store the lift-over coordinates from BALB/cJ genome to C57BL/6J genome (i.e., mm10 genome). This tool additionally provides a function for shifting mapped data from another genome to the reference genome, which makes it possible to map the data from different strains to their respective genomes first and shift to the same reference genome later for identifying differential sites. The BALB/cJ genome used in this example was prepared following the pipeline suggested in [MMARGE documentation](https://github.com/vlink/marge/blob/master/MMARGE_documentation.pdf) **Section 6.1.2-6.1.4**. 

_Side note: the ChIP-seq data downloaded in **step 1** were processed following the pipeline in **Section 6.1.5-6.1.7** except that we used a combination of HOMER and IDR to call peaks (similar to ENCODE pipeline) instead of using only HOMER default settings._

To extract sequences from both C57BL/6J and BALB/cJ genome, we use `MMARGE.pl extract_sequences`:
```bash
#Download prepared files for C57BL/6J and BALB/cJ genome
wget http://homer.ucsd.edu/zeyang/maggie/genomes/C57BL6.tar.gz
wget http://homer.ucsd.edu/zeyang/maggie/genomes/BALBC.tar.gz

#Decompress files
tar -xzf C57BL6.tar.gz
tar -xzf BALBC.tar.gz

#Extract sequences from both genomes
##BALB/cJ-specific regions
MMARGE.pl extract_sequences -ind BALBC -file BALBC_spec_C57BL6.txt -data_dir . -output BALBC_spec_C57BL6_ref.fa #positive sequences
MMARGE.pl extract_sequences -ind C57BL6 -file BALBC_spec_C57BL6.txt -data_dir . -output BALBC_spec_C57BL6_mut.fa #negative sequences
##C57BL/6J-specific regions
MMARGE.pl extract_sequences -ind C57BL6 -file C57BL6_spec_BALBC.txt -data_dir . -output C57BL6_spec_BALBC_ref.fa #positive sequences
MMARGE.pl extract_sequences -ind BALBC -file C57BL6_spec_BALBC.txt -data_dir . -output C57BL6_spec_BALBC_mut.fa #negative sequences
```
#### `-ind`
Specify the genome to extract sequences from. 

#### `-file`
Input file with differential regions. It is required to be in the [HOMER peak file format](http://homer.ucsd.edu/homer/ngs/peaks.html). 

#### `-data_dir`
Replace with the directory where you put your prepared genomes or the downloaded prepared files.

#### `-output`
Specify the output file to store sequences. 

# Step 4: Run MAGGIE
Finally, run maggie_fasta_input.py for FASTA file as the input format.
```bash
python maggie_fasta_input.py \
BALBC_spec_C57BL6_ref.fa,C57BL6_spec_BALBC_ref.fa \
BALBC_spec_C57BL6_mut.fa,C57BL6_spec_BALBC_mut.fa \
-o ./maggie_output/ \
-p 8
```
### `BALBC_spec_C57BL6_ref.fa,C57BL6_spec_BALBC_ref.fa` -- Positive sequences
### `BALBC_spec_C57BL6_mut.fa,C57BL6_spec_BALBC_mut.fa` -- Negative sequences

This script requires the positive and negative sequences to be placed in separate files. Since we have differential regions identified from each mouse strain, the script will automatically concatenate the input files together before conducting MAGGIE analysis. 

Important notes: 

1) the input positive and negative sequences must **form pairs** in the files from each sample; 

2) the sequence IDs are suggested to be **identical** for sequences in a pair, or at least they need to **share a unique prefix**. 

For example, sequence "chr10_116565062_116565262_BALBC_1" in file `BALBC_spec_C57BL6_ref.fa` and sequence "chr10_116565062_116565262_C57BL6_1" in file `BALBC_spec_C57BL6_mut.fa` are the positive and negative sequence, respectively, of one sequence pair.

### `-o`
Specify a folder to store output files. The output files from this script are similar to those from `maggie_vcf_input.py` that are summarized [here](https://github.com/zeyang-shen/maggie/wiki/Discover-TF-binding-motifs-affected-by-QTLs#output-files). 

### `-p`
It is recommended to run MAGGIE in parallel process. An estimate of the running time is given [here](https://github.com/zeyang-shen/maggie/wiki/FAQ#computation-and-algorithm). 