# General
* Why should I use MAGGIE?

> If you are bothered by a long list of enriched motifs from traditional tools and would like to narrow down to those that are most likely to have a function, you should consider MAGGIE. 

* How is MAGGIE different from motif enrichment tools (e.g., HOMER, MEME)?

> 

* Can I use MAGGIE on different cell types or the same cell type under different conditions?

> No, if you are looking for a one-time analysis to give you a list of differential motifs that are significant only for one cell type or one condition rather than the other. The best way of using MAGGIE is to apply it to each cell type or condition separately and compare the results from different scenarios.

# Input
* How should I format my own data to fit the input of MAGGIE?

# Output
* How should I interpret the output from MAGGIE?

# Computation and algorithm
* What is the _motif score_ that MAGGIE uses for computation?

* How much time/memory does it take to run MAGGIE?
> It takes about 1.5 hour and 100MB RAM on a single core of my 2.8GHz Macbook Pro to run MAGGIE on 2,000 pairs of 200-bp input sequences using ~1,000 PWMs from 2020 JASPAR core vertebrates. The time and memory complexity are both linear in the size of samples (both the number and the length of sequences) and the number of motifs. The majority of the running time is spent on motif score computation. It is highly recommended to compute motif scores in parallel using `-p #core` flag.