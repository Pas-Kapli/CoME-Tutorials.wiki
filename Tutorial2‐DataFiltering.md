## Introduction

Identifying homologous residues across genomic regions entails aligning nucleotides of homologous sequences so that, in the final multiple sequence alignment, the residues in each column of the alignment should have descended from the same ancestral residue.




## Alignment Filtering

We are interested in accurately reconstructing orthologous sequences and often aim to avoid misaligned areas that might assume false site homology that might affect phylogenetic inference. A common strategy is to filter ambiguously aligned regions. Filtering can be based on ad hoc criteria regarding alignment quality such as gappyness and sequence similarity or by retaining only the alignment positions that are robust to changes in alignment parameters. Reports on the impact of alignment trimming on the quality of downstream phylogenetic analysis vary (e.g., [Tan et al., 2015](https://academic.oup.com/sysbio/article/64/5/778/1685763), [Talavera and Castresana, 2007](https://academic.oup.com/sysbio/article/56/4/564/1682121)), and hence trimming using automated pipelines should be used cautiously.

We will follow a very mild trimming approach that aims to remove extremely divergent sequences (for our dataset) and loci with mostly missing data.



## SNP data filtering and locus reconstruction

## Transcriptome data filtering 