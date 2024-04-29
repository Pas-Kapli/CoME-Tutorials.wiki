# Introduction

In modern phylogenomic analysis, we are often dealing with hundreds of loci and it becomes impossible to work on each of them individually. The automated handling of so many files (via pipelines, for-loops etc) makes the analysis possible but at the same time, there is the risk that we get alienated from our data. In other words, we might have built a faulty impression of our data corresponding more to expectations rather than reality. 

The **first aim** of this practical is to help us build a mindset of getting a sense of our data and maintaining an understanding throughout data manipulations like data filtering. 

The **second aim** is to help you practice bash commands and scripting with files and analyses related to phylogenomics. For several of the tasks, scripting is required for finding the answer - in all cases it will be possible to do it with bash otherwise a script will be provided. The commands are given but it is recommended to try to understand the commands or even construct them on your own. In most cases, there is more than one way of completing the task.

# Overview of exercise:

We will use a dataset aiming to represent the animal phylogeny (a description of how it was generated is provided below). 

**Step 1:**
We will first get an understanding of the data, how many loci are there, how many samples per locus etc. 

**Step 2:**
We will monitor how different filtering options affect the phylogenetic signal in our data.


We will do three types of filtering: 1) mild filtering for extreme gappyness reduction, 2) mainstream filtering with trimal, and 3) outlier filtering with PhylteR. We will evaluate their effect by means of average *monophyly score*.  The monophyly score measures how well, on average, each of the gene-trees reconstructs each of the phyla (i.e. clades that we are certain of their monophyly) included in the dataset. 


# Description of data

We will use 98 samples corresponding to 21 phyla spanning the animal phylogeny. All samples used are publicly available in NCBI and other sources. The total amount of loci we will be using is 978.

<details>
<summary><b>Previous steps of data processing:</b></summary>
<br> 


The transcriptomes were assembled de novo from the retrieved transcriptome samples using the Trinity pipeline (Grabherr et al., 2011) . Protein coding regions were extracted from each assembly using TransDecoder (Haas et al. 2013, https://github.com/TransDecoder), as follows: i) initially, Open Reading Frames (ORFs) of minimum 100 amino acids were predicted, ii) subsequently, they were scanned against the Pfam (Finn et al. 2016) and the Uniprot (The UniProt Consortium, 2017) databases and iii) finally, the likely coding sequences (CDs) were predicted, making sure that the peptides with either a blast or pfam hit were retained kept in the final set of CDs.

To identify orthologous genes among the 98 transcriptome samples we used a pipeline called "Forty-Two" (available as a Bitbucket repository https://bitbucket.org/dbaurain/42/). In a single run, the pipeline attempts to enrich a given multiple sequence alignment (MSA) with corresponding orthologous sequences from a single or multiple transcriptome samples. Forty-two uses a multiple Best Reciprocal Hit (multi-BRH) strategy.

The alignment of each orthologous group was carried out with the mafft-linsi approach.

</details>

# Set up and download data

Setup a directory for this tutorial and download the mafft alignments, the necessary python3 scripts and the "phyla-groups.txt" file that contains the grouping of taxa into phyla:

```
mkdir practical2
cd practical2
wget XXX phyla-groups.txt
mkdir mafft 
wget XXX alignments
cd ../
mkdir scripts
cd scripts
wget XXX
```

# Step 1 - understanding data

###  **Q: How many sequences are there per locus?**

<details>
<summary><b>Command</b></summary>
<br>

```
cd ../mafft
for i in *mafft; do echo -n "$i "; grep ">" $i | wc -l; done | sort -n -k2
```

</details>

Let's get rid of the loci with less than five sequences:

```
mkdir discarded
mv EOG091G04FV.mafft EOG091G0BWJ.mafft EOG091G0I85.mafft EOG091G18YA.mafft EOG091G05N4.mafft discarded 
```

### **Q: How well represented are the animal phyla per locus?**

Hint: you will need to use the "phyla-groups.txt" that you downloaded earlier and use a nested for loop.

<details>
<summary><b>Command</b></summary>
<br>

```
for j in *mafft; do for i in `grep ">" $j | cut -f2 -d">"`; do grep $i ../phyla-groups.txt; done | cut -f1 -d$'\t' | sort | uniq -c | wc -l; done | sort -n

```
(..takes a couple of minutes)


Use this alternative if you want the filename to show-up:

```
for j in *mafft; do echo -n "$j "; for i in `grep ">" $j | cut -f2 -d">"`; do grep $i ../phyla-groups.txt; done | cut -f1 -d$'\t' | sort | uniq -c | wc -l; done | sort -n -k 2
```
</details>

### **Q: How do the alignments look like?** (open a few with seaview or something similar)

### **Q: Do you think it's ok to use them as they are? Can you identify some problems?**



### Calculate the average monophyly score across loci

To calculate the average monophyly score we need the gene trees, therefore we need to perform a tree search. Even with the simplest tree search command shown below it will take hours to infer all 978 trees. You can do one of the inferences and download the remaining of the trees with the wget command provided below

```
cd ..
mkdir gene-trees-phase1
raxml-ng --search1 --msa ../mafft/EOG091G1CLN.mafft --model WAG+G --prefix EOG091G1CLN.mafft
rm *
wget raxml-trees-phase1
```

Tip: if you have access to a server you can parallelise the gene-tree searches with the bash command "parallel". Example command:

```
parallel --jobs 15 "raxml-ng --search1 --msa {}.mafft --model WAG+G" < Accs.txt
```

We can now calculate the monophyly score

```
for i in *bestTree; do python3 ../scripts/monophyly-score.py $i ../phyla-groups.txt; done >  ../monophyly_scores-1.txt
cd ../
awk '{ total += $3 } END { if (NR > 0) print total / NR }' monophyly_scores-1.txt
```

# Step 2 - filtering

## Mild site/taxa filtering

### Remove sequences that have >80% missing data.

```
NEEDS CONVERTING TO PYTHON3
for i in *mafft; do ../scripts/filter_gappy_taxa.py $i 0.8; done
```

###Remove loci that contain < 10 phyla representatives.
```
mkdir discarded2
mv `for j in *nogappy; do echo -n "$j "; for i in `grep ">" $j | cut -f2 -d">"`; do grep $i ../phyla-groups.txt; done | cut -f1 -d$'\t' | sort | uniq -c | wc -l; done | awk '$2 < 10'  | cut -f 1 -d" " | paste -s -d" "` discarded2/
```
### Remove columns with all missing data but a single taxon.
```
for i in *nogappy; do ../scripts/filter_alignment-sites.py $i 1; done
rm *nogappy
```

### Download gene-trees
```
wget
```

### Recalculate monophyly score
```
for i in *bestTree; do python3 monophyly-score.py $i ../phyla-all-groups-sub.txt; done > monophyly_scores-2.txt

awk '{ total += $3 } END { if (NR > 0) print total / NR }' monophyly_scores-2.txt
```

## Trimal site filtering
Alignment site filtering is most often based on ad hoc criteria regarding alignment quality such as gappyness and sequence similarity or by retaining only the alignment positions that are robust to changes to alignment parameters. Nevertheless, reports on the impact of alignment trimming on the quality of downstream phylogenetic analysis vary and hence trimming should be used cautiously. 

Here we will use a popular alignment tool caller [Trimal](https://academic.oup.com/bioinformatics/article/25/15/1972/213148?login=false) and we will try to understand the effect of this filtering to the phylogenetic signal of our gene-trees based on the monophyly score. 

### Run Trimal
```
for i in *mafft; do trimal -automated1 -in $i -out $i.trimal; done
```
### Download gene-trees
```
wget
```

### Recalculate monophyly score
```
for i in *.bestTree; do python3 ../scripts/monophyly-score.py $i ../phyla-groups.txt; done > monophyly_scores-4.txt

awk '{ total += $3 } END { if (NR > 0) print total / NR }' monophyly_scores-4.txt
```

## Phylter - taxa/locus filtering

Besides alignment filtering, there is often a step of identifying outlier sequences either due to artifactual (e.g. contaminations, misalignments) or real biological reasons (biases in state composition, rate of evolution etc.). There are several pipelines aiming to tackle such problems, however, the effect of data removal is not well understood.

We will perform a filtering step with [PhylteR](https://academic.oup.com/mbe/article/40/11/msad234/7330000?login=false) and we will try to understand the effect of this filtering to the phylogenetic signal of our gene-trees based on the monophyly score. 


```
cd  ../gene-trees-phase2
cat *bestTree > all-trees-phase2.txt
R
```

within R
```
> library(phylter)
> trees <- ape::read.tree("all-trees-phase2.txt")
> results <- phylter(trees, bvalue = 0, distance = "patristic", k = 3, k2 = 3, Norm = "median", Norm.cutoff = 0.001, gene.names = NULL, test.island = TRUE, verbose = TRUE, stop.criteria = 1e-5, InitialOnly = FALSE, normalizeby = "row", parallel = TRUE)
> results$Final$Outliers
> write.phylter(results, file = "phylter.out"
```

Download gene-trees and calculate average monophyly score
```
wget  XXXXXXX

for i in *trimal.raxml.bestTree; do python3 ../monophyly-score.py $i ../phyla-all-groups-sub.txt; done > monophyly_scores-4.txt

awk '{ total += $3 } END { if (NR > 0) print total / NR }' monophyly_scores-4.txt
```


### Q How much data were lost in each of the steps?
### Q Did the quality of the data improve?
### Q Do you think the results would change if you re-did the gene-tree inferences at each step?
### Q What would be an alternative explanation for the score drop in trimal results?
