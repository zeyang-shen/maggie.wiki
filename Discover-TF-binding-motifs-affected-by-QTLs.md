# Overview
This tutorial is about using [VCF](https://en.wikipedia.org/wiki/Variant_Call_Format) file as input to discover which motifs are associated with the variants provided in the file. In this example, we will replicate a piece of Figure 3C of our paper, in which we test the DNase QTLs from [Degner et al., 2012](https://www.nature.com/articles/nature10808) for chromatin accessibility in the lymphoblastoid cell line.

Here is the total analysis. We will go through each step in the subsequent sections.

```bash
#Download relevant data
wget http://homer.ucsd.edu/zeyang/maggie/QTL/dsQTL.vcf #QTLs

#Run MAGGIE
python maggie.py --vcf \
./data/QTL/DNase/dsQTL.vcf \
hg18 \
-e 6 \
-o ./data/QTL/DNase/maggie_output/
```

# Step 1: Download the data
Download the DNase QTLs in the format of VCF.
```bash
wget http://homer.ucsd.edu/zeyang/maggie/QTL/dsQTL.vcf 
```
Besides the default columns for VCF file such as variant position and reference and alternative allele, MAGGIE requires an extra column that indicates the effect sizes of each variant ("Beta" column in the file dsQTL.vcf). Effect size is necessary for MAGGIE to associate the direction of the change of motif induced by a certain variant with the direction of the change of histone function. This is also what distinguishes MAGGIE from conventional motif enrichment tools. 

If you would like to test on other types of QTLs (histone modification QTLs) listed in Figure 3C from [Grubert et al., 2015](https://pubmed.ncbi.nlm.nih.gov/26300125/), here are the links to download those data.
```bash
#H3K27ac QTLs
wget http://homer.ucsd.edu/zeyang/maggie/QTL/H3K27ac.vcf
#H3K4me1 QTLs
wget http://homer.ucsd.edu/zeyang/maggie/QTL/H3K4me1.vcf
#H3K4me3 QTLs
wget http://homer.ucsd.edu/zeyang/maggie/QTL/H3K4me3.vcf
```
# Step 2: Split variants based on regions (optional)
If there could be a chance that the functional motifs for chromatin accessibility (or other epigenomic features) vary by genomic regions (e.g., distal enhancers vs. promoters), you would probably like to split the variants before running MAGGIE. You can always test on the whole set and then refine your analysis by looking at subsets.
```bash
python splitVariants.py \
dsQTL.vcf \
hg18 \
--overlap 100 \
-o .
```
### `hg18`
Specify the genome coordinate that the positions in VCF are based on. Those DNase QTLs were identified using the hg18 genome. If you try other types of QTLs mentioned before, replace it with `hg19`. The software will look for GFF3 file for the specified genome in /path/to/maggie/data/genomes/. In this case, if "hg18.gff3" does not exist, it will automatically download a GFF3 file into /path/to/maggie/data/genomes/. If you have the annotation file stored in a different path, you can directly specify /path/to/your/FASTA/file.gff3. 

### `--overlap`
The range extended from variants to overlay with genomic annotations. The rule of thumb is to make it the same as the size you would like to account for motifs in the next step (i.e., `--size` flag in the next step).

### `-o`
Specify a folder to store output files, which include a summary file of annotations (`allAnnotation.txt`) and subsets of variants split into different categories, including intergenic (`variants_Intergenic.vcf`), intronic (`variants_intron.vcf`), and near TSS (`variants_TSS.vcf`). 

# Step 3: Run MAGGIE
Next, run maggie.py with the --vcf flag for VCF file.
```bash
python maggie.py --vcf \
dsQTL.vcf \
hg18 \
--size 100 \
--effect 6 \
-o ./maggie_output/ \
-p 8
```
### `--vcf`
Specify that the input file is in VCF. This format requires at least 6 columns to indicate chromosome (1st), position (2nd), variant ID (3rd), reference allele (4th), alternative allele (5th), and effect size (determined by `-e` flag). This format works best for summary data like QTLs and allele-specific sites.

### `hg18`
Specify the reference genome. Again, for the histone modification QTLs mentioned before, replace it with `hg19`. As a default, the software will look for FASTA file for the specified genome in /path/to/maggie/data/genomes/. In this case, if "hg18.fa" does not exist, it will automatically download a FASTA file into /path/to/maggie/data/genomes/. If you have the genome file stored in a different path, you can directly specify /path/to/your/FASTA/file.fa. 

### `--size`
The range of expanded region around variants to conduct analysis. The default is 100 bp, which focuses on the proximal area of any given variant within the open chromatin region. 

### `--effect/-e`
The `e`th column in VCF file represents effect size. Here the 6th column with header "Beta" includes the effect size of those DNase QTLs on DNase signal. 

### `-o`
Output folder that stores several result files from MAGGIE. 

### `-p`
The number of processors to run MAGGIE in parallel for motifs. It is recommended to use multiple processors, which can greatly reduce computing time. Using 2 cores will take approximately half the time of running on a single core!

# Output files

