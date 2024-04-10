Welcome to the CoME-Tutorials wiki!

<b>Session Overview
* Introduction: Using Manuals
  * What does the program do? 
    * Try some of the examples
  * What are the command line arguments?
    * Long vs short
  * What are the input files?
    * Which are required?
    * Which are options?
    * What is the format?
  * Is there a control file?
  * What is the output of the program?
* Demo Exercises 1 and 2
  * What do I want to happen? 
  * Check the input files
    * Do they exist?
    * Are they in the right format?
      * Actually open the files if possible using appropriate visualization software- FigTree, aliview, tracer, etc.
      * If you can't visually inspect them, use unix tools to do a dummy check
  * Run the program
    * Did you get any errors or warnings?
      * What are they? Are they informative?
    * Did the program run to completion?
  * Check the output files
     * Do they exist?
     * Do they make sense?
       * Actually open the files if possible
* Exercises on your own time. We know there are errors! That's the point!
  * You can use: 
    * Manuals
    * Google
    * Google groups/github
    * Original papers (might not be that helpful depending on the issue)
    * Your neighbor (if you've tried the manuals and google)
* Discussion of exercises
  * Warnings vs errors: There might be a problem vs there is a problem
    * You should check for warnings!
  * You should assume there may be errors every time you run a program or pipeline until you've tested it even if it ran for someone else
    * Using different versions of program can lead to different errors. 
    * You may also need to install libraries or other dependencies.

<details>
<summary><b>Exercise 1 </summary>
<br>
You want to estimate a time calibrated phylogeny of several primates using mcmctree, a program in paml. The program required a control file which specifies the names of several input files, such as a file with the tree topology, model choices, priors, and MCMC parameters. A detailed description can be found in the manual. There are two ways to downloads the files. You can clone the github repository: 

```
git clone https://github.com/Pas-Kapli/CoME-Tutorials.git
cd CoME-Tutorials
```

If you clone the repository, it will include all of the files for this tutorial. You do not need to do it for each exercise. Alternatively, you can download the necessary files and then extract them from the tar file.

```
wget ex_1.tar.gz
tar -xzvf ex_1.tar.gz
```

You try to run the program using the code below, but you get an error message. (You may need to change the path to the mcmctree executable depending how you installed the program.) 

```
mcmctree mcmctree.ctl
```
The tutorial for mcmctree can be found at http://abacus.gene.ucl.ac.uk/software/MCMCtree.Tutorials.pdf .
The manual for all of paml can be found at http://abacus.gene.ucl.ac.uk/software/pamlDOC.pdf .
There are multiple versions of the paml documentation. You can feel free to use whichever you find, but the ones above should be sufficient.

<b>Determine the cause of the error and correct it to estimate a time calibrated tree. 


</details>

<details>
<summary><b>Exercise 2</b></summary>
<br>
You want to run a species delimitation analysis using [mPTP](https://github.com/Pas-Kapli/mptp) a tool that clusters the tips of a phylogeny into putative species. The only input required is a binary phylogenetic tree. Check the documentation [here](https://github.com/Pas-Kapli/mptp/wiki). 

A basic command for performing the delimitation is the following:

```mptp --ml --multi --tree_file Gallotia.tre --output_file delimitation --outgroup Lacerta_lepida```

"Gallotia.tre" is the input tree file and "Lacerta_lepida" is one of the outgroups included in the dataset. 

You can download the input tree file with the following command in your working directory:

```
wget Gallotia.tre
```

If the analysis runs correctly we should see something like the following printed on the screen:

```
mptp 0.2.5_linux_x86_64, 15GB RAM, 8 cores
https://github.com/Pas-Kapli/mptp
Parsing tree file...
Loaded unrooted tree...
Converting to rooted tree...
Number of edges greater than minimum branch length: 93 / 128
Score Null Model: 267.532663
Best score for multi coalescent rate: 379.572833
LRT computed p-value: 0.000000
Writing delimitation file delimitation.txt ...
Number of delimited species: 10
Creating SVG delimitation file delimitation.svg ...
Done...
```

There should also be two output files in your home directory: delimitation.svg  delimitation.txt 

**If that's not your outcome can you figure out what the problem might be?**


</details>


<details>
<summary><b>Exercise 3</summary>
<br>
You have several sequence files created with data from the Thousand Genomes Project that you first need to combine into one file and then align. The sequence files are listed in sequenceFiles.txt. Download the files and untar them with the following commands.

```
wget ex_3.tar.gz
tar -xzvf ex_3.tar.gz
```

Take a look at the list of files in sequenceFiles.txt and some of the individual sequence files. 
The script below is in the file example3.sh. It is supposed to combine the files and then align the sequences using muscle. The script does not produce your alignment, msa_align.fa.  Note, you may have to change the path to muscle depending where you installed it.

```
#!/bin/bash

# This is included so you don't duplicate all the sequences
# if you run this script multiple times. 

rm -f sequenceToAlign.txt

for seq in $(cat sequenceFiles.txt)
do
        # Add sequence to file
        cat ${seq} >> sequenceToAlign.txt

done

sed -i 's/\t/\n/g' sequenceToAlign.txt

muscle -align sequenceToAlign.txt -output msa_align.fa &> outMuscle

```

<b> Determine why the script does not produce the expected output.
</details>

<details>
<summary><b>Exercise 4 </summary>
<br>
You want to create a multiple sequence alignment using the sequences listed in sequenceFiles.txt, similar to example 3. Download the files and untar them using the following commands.

```
wget ex_4.tar.gz
tar -xzvf ex_4.tar.gz
```

You run the script example4.sh, shown below. You notice a warning message in outMuscle. 

```
#!/bin/bash

# This is so the script can be run multiple times
# without needing to remove the sequence file 
# created previously.
rm -f sequenceToAlign.txt

for seq in $(cat sequenceFiles.txt)
do

        # Add sequence to file
        cat ${seq} >> sequenceToAlign.txt

done

# Formatting the sequences for muscle
sed -i 's/\t/\n/g' sequenceToAlign.txt

muscle -align sequenceToAlign.txt -output msa_align.fa &> outMuscle

```
<b> Determine the cause of the warning message and how you would run the program without warnings.
</details>

<details>
<summary><b>Exercise 5</summary>
<br>

raxml-ng with unaligned sequences

Download the following dataset with the following command:

```
wget  Gallotia.COI.fasta
```

Try inferring a gene tree with the following raxml-ng command:
```
raxml-ng --search1 --msa Gallotia.COI.fasta --model GTR+G 
```
If the analysis runs correctly you should get the following output files in your working directory:

Gallotia.COI.raxml.bestModel  Gallotia.COI.raxml.log  Gallotia.COI.raxml.reduced.phy
Gallotia.COI.raxml.bestTree   Gallotia.COI.raxml.rba  Gallotia.COI.raxml.startTree

**If that's not the case can you identify what the problem is?**

</details>




<details>
<summary><b>Exercise 6</summary>
<br>

You want to run a bash command that executes a chain of other tools as follows:
1. It downloads a fasta file
2. It aligns the sequences
3. It runs a raxml phylogenetic inference
4. It performs a species delimitation with mPTP

If the script runs successfully it should print:

```
Step1: Downloading data.. This alignment contains 65 sequences
Step2: Aligning sequences with mafft..
Step3: Running RAxML..
Step4: Running Species delimitation with mptp:
Final result: The number of delimited species is 10
```

**Can you identify what went wrong?**

</details>





<details>
<summary><b>Exercise 7 </summary>
<br>
You want to estimate a time calibrated phylogeny of HIV sequences using mcmctree, a program in paml. First, download and untar the necessary files.

```
wget ex_7.tar.gz
tar -xzvf ex_7.tar.gz
```

You try to run the program using the code below, but you get an error message.  Again, you may need to change the path to the mcmctree executable depending how you installed the program. The manuals for paml and mcmctree are listed in Exercise 1.

```
mcmctree mcmctree.ctl
```
<b> Determine the cause of the error and correct it to estimate a time calibrated tree.
</details>

<b>Challenge Problems
<details>
<summary><b>Exercise 8 </summary>
<br>
You want to create maximum likelihood phylogeny using raxml-ng with data from the Thousand Genomes Project. Download and untar the files.

```
wget ex_8.tar.gz
tar -xzvf ex_8.tar.gz
```

You run the script, whose contents are shown below, which combines all the sequences into one file and then runs raxml-ng. The program runs, but produces many warning messages. 

```
#!/bin/bash

# This is so you can run the script multiple times
# with adding the sequences multiple times
rm -f msa.txt

for seqfile in $(cat sequenceFiles.txt)
do
	name=$(cat $seqfile | awk '{ print $1}')

	# Check to make sure sequence isn't empty
	if [[  $(cat $seqfile | awk '{print $2}' | grep [^-]) ]]; then

		seq=$(cat $seqfile | awk '{print $2}')

	fi

	# Add sequence to file
	echo ${name} >> msa.txt
	echo ${seq} >> msa.txt


done


raxml-ng --msa msa.txt --model JC --msa-format FASTA
```
<b> Some of the warning messages reflect the variation in the data, while some of them are due to mistakes. What is the mistake? 
</details>

<details>
<summary><b>Exercise 9</summary>
<br>

Download another Gallotia dataset with the following command:

```
wget  Gallotia.COI.fasta
```

Try inferring a gene-tree with the following command:
```
raxml-ng --search1 --msa seq.txt --model GTR+G --force
```
If the analysis runs correctly you should get the following output files in your working directory:
seq.raxml.bestModel  seq.raxml.log  seq.raxml.reduced.phy
seq.raxml.bestTree   seq.raxml.rba  seq.raxml.startTree

**If that's not the case can you identify what the problem is?**
</details>





