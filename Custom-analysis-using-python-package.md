# Overview
We also provide python APIs to conduct every step of the motif analysis in MAGGIE separately. It will be extremely useful if you would like to 1) customize your statistical testing methods, or 2) obtain intermediate results (e.g., motif scores) instead of going straight to summary statistics. 

### Python package
```python
from maggie import score, utils

# read positive and negative sequences
pos_seq_file = './data/ASB/CTCF_binding_alleles.fa'
neg_seq_file = './data/ASB/CTCF_nonbinding_alleles.fa'
pos_seq_dict = utils.read_fasta(pos_seq_file)
neg_seq_dict = utils.read_fasta(neg_seq_file)

# load motif PWMs
motif_dict = score.load_motifs('./data/JASPAR2020_CORE_vertebrates_motifs/')

# test for one motif, and store p-values and score differences
name, ID, _, pvals, score_diffs = score.test_one_motif(motif_dict['CTCF$MA0139.1'], pos_seq_dict, neg_seq_dict)

# print results
print('Signed -log10(p-value) for %s-%s is: %.2f' % (name, ID, pvals[0]))
```

