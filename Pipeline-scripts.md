# FASTA input: maggie_fasta_input.py
This script takes positive and negative sequences from FASTA files and conduct MAGGIE analysis. 
```bash
python ./bin/maggie_fasta_input.py [posFile] [negFile] -o [directory]
```
| argument         | description                                                                                                                            | default                                    |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|
| posFile          | fasta file(s) that contain positive sequences; multiple files should be separated by comma without space (e.g., file1,file2,file3,...) | required user input                        |
| negFile          | fasta file(s) that contain negative sequences that should have the same sequence identifiers as positive sequences to form pairs       | required user input                        |
| -o               | directory to store output files; by default, a new folder will be created under the current path                                               | ./maggie_output/                           |
| --motifPath      | directory that stores motif files                                                                                                      | ./data/JASPAR2020_CORE_vertebrates_motifs/ |
| -m               | specify motifs to compute; multiple motifs should be separated by comma without space (e.g., SPI1,CEBPB)                               | all motifs from `--motifPath`              |
| -p               | number of processors to run                                                                                                            | 1                                          |
| -R               | Flag to overwrite the output folder specified by `-o` if it already exists                                                               | False                                      |
| -mCut            | cutoff for merging similar motifs; should be a float value ranging from 0 (merge everything) to 1 (no merging at all)                  | 0.6                                        |
| -sCut            | cutoff for calling significance based on FDR values                                                                                    | 0.05                                       |
| -T               | number of top motif scores to be used to compute for representative motif score                                                        | 1                                          |
| --saveDiff       | Flag for saving motif score differences. This file can be large.                                                                       | False                                      |
| --linear         | Change to linear model for analysis                                                                                                    | False                                      |