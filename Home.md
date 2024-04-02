Welcome to the CoME-Tutorials wiki!

<details>
<summary><b>Exercise 1</b></summary>
<br>
bla bla blabla bla blabla bla blabla bla blabla bla bla

```
some code if necessary
```
</details>


<details>
<summary><b>Exercise 2</summary>
<br>
You have several sequence files that you first need to combine into one file and then align. You've chosen to use the program muscle to create your alignment. The script below is in the file example2.sh. The script does not produce your alignment, msa_align.fa. Determine why you don't have the expected output. Note, you may have to change the path to muscle depending where you installed it.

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