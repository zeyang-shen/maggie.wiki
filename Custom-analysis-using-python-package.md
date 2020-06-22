# Overview
We also provide python APIs to conduct every step of the motif analysis in MAGGIE separately. It will be extremely useful if you would like to 1) customize your statistical testing methods, or 2) obtain intermediate results (e.g., motif scores) instead of going straight to summary statistics. 

# Import packages
```python
import sys
sys.path.append('/path/to/your/cloned/maggie/folder/')
from maggie import score, utils
```

# Read positive and negative sequences
```python
pos_seq_file = './data/AlleleSpecificBinding/CTCF_binding_alleles.fa'
neg_seq_file = './data/AlleleSpecificBinding/CTCF_nonbinding_alleles.fa'
pos_seq_dict = utils.read_fasta(pos_seq_file)
neg_seq_dict = utils.read_fasta(neg_seq_file)
```
Positive and negative sequences are required to form pairs and have the same order after sorting by their sequence IDs in FASTA files. To make sure that the analysis will be done on the correct sequence pairs, it is recommended to give identical IDs to your sequences belonging to the same pair. 

# Load motif PWMs
```python
motif_dict = score.load_motifs('./data/JASPAR2020_CORE_vertebrates_motifs/')
```
Currently, this module only supports motif files in JASPAR format and requires separate files for different motifs with all the files stored in one folder. 

# Run MAGGIE to test a specific motif
This way enables you to save motif score differences.
```python
name, ID, _, pvals, score_diffs = score.test_one_motif(motif_dict['CTCF$MA0139.1'], pos_seq_dict, neg_seq_dict)
```
# print results
print('Signed -log10(p-value) for %s-%s is: %.2f' % (name, ID, pvals[0]))