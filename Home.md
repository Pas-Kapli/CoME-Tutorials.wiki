Welcome to the CoME-Tutorials wiki!

<details>
<summary><b>Exercise 1</b></summary>
<br>
bla bla blabla bla blabla bla blabla bla blabla bla bla


You can find the data required here: [test data](https://raw.githubusercontent.com/Pas-Kapli/CoME-Tutorials/main/exec-test/Gallotia.con.tre?token=GHSAT0AAAAAACP3N5I5U52Y43IZNKIRGOTWZQNZEIQ)

or you can download it with:
```
wget https://raw.githubusercontent.com/Pas-Kapli/CoME-Tutorials/blob/main/exec-test/Gallotia.con.tre
```
</details>


<details>
<summary><b>Exercise 2</summary>
<br>
You have several sequence files that you first need to combine into one file and then align. The sequence files are listed in sequenceFiles.txt. You've chosen to use the program muscle to create your alignment. The script below is in the file example2.sh. The script does not produce your alignment, msa_align.fa. Determine why you don't have the expected output. Note, you may have to change the path to muscle depending where you installed it. This is data from the Thousand Genomes Project.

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
</details>


<details>
<summary><b>Exercise 3</summary>
<br>
bla bla blabla bla blabla bla blabla bla blabla bla bla

```
some code if necessary
```
</details>


<details>
<summary><b>Exercise 5 </summary>
<br>
You want to create a multiple sequence alignment using the sequences listed in sequenceFiles.txt, similar to example 2. You run the script example5.sh, shown below. You notice a warning message in outMuscle. Determine the cause of the warning message and how you would run the program without warnings.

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
</details>

<details>
<summary><b>Exercise 6 </summary>
<br>
You want to create maximum likelihood phylogeny using raxml-ng with data from the Thousand Genomes Project. You run the script, whose contents are shown below, which combines all the sequences into one file and then runs raxml-ng. The program runs, but produces many warning messages. Some of the warning messages reflect the variation in the data, while some of them are due to mistakes. What is the mistake? 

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
</details>

<details>
<summary><b>Exercise 8 </summary>
<br>
You want to estimate a time calibrated phylogeny of several primates using mcmctree, a program in paml. You try to run the program using the code below, but you get an error message. Determine the cause of the error and correct it to estimate a time calibrated tree. Again, you may need to change the path to the mcmctree executable depending how you installed the program.

```
mcmctree mcmctree.ctl
```
</details>


<details>
<summary><b>Exercise 9 </summary>
<br>
You want to estimate a time calibrated phylogeny of HIV sequences using mcmctree, a program in paml. You try to run the program using the code below, but you get an error message. Determine the cause of the error and correct it to estimate a time calibrated tree. Again, you may need to change the path to the mcmctree executable depending how you installed the program.

```
mcmctree mcmctree.ctl
```
</details>