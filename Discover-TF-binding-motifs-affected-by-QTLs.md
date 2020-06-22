# Overview
This tutorial is about using [VCF](https://en.wikipedia.org/wiki/Variant_Call_Format) file as input to discover which motifs are associated with the variants provided in the file. In this example, we will replicate a piece of Figure 3B of our paper, in which we test the DNase QTLs from [Degner et al., 2012](https://www.nature.com/articles/nature10808) for chromatin accessibility in the lymphoblastoid cell line.

Here is the total analysis. We will go through each step in the subsequent sections.

```bash
#Download relevant data
wget #QTLs

#Run MAGGIE
python ./bin/maggie_vcf_input.py \
./data/QTL/DNase/dsQTL.vcf \
hg18 \
-e 6 \
-o ./data/QTL/DNase/maggie_output/
```

# Step 1: Download the data
