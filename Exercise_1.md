## 1. Download the Fasta files using the link:
```
– https://drive.google.com/file/d/1hdKcsY2FPshxs19mMpvNB6BSuM-LtNco/view?usp=sharing
– https://drive.google.com/file/d/1aABeXUPSyqpw91kQuxXIsaFwD0-n9eOe/view?usp=sharing
```
## 2. Log on to the GACRC.
```
yz44311@teach.gacrc.uga.edu
Password & Duo
```
## 3. Create a directory in your folder named: Exercise_1
```
cd /scratch/yz44311
mkdir Exercise_1
```
## 4. Change into this directory.
```
cd /scratch/yz44311/Exercise_1
```
## 5. Transfer the two Fasta files from Local to this Directory.
Use WinScp to transfer the two Fasta files to /home/yz44311/
```
cp ~/Fasta_1.txt.txt /scratch/yz44311/Exercise_1
cp ~/Fasta_2.txt.txt /scratch/yz44311/Exercise_1
cd /scratch/yz44311/Exercise_1
ls
```
The two Fasta files was transfered to the Exercise_1.
## 6. Create a nano script to count the number of fasta sequences in the files: script.sh
```
nano script.sh
```
```
#!/bin/bash

echo "Counting  FASTA sequences"

echo "Fasta_1.txt.txt"
grep -c "^>" Fasta_1.txt.txt

echo "Fasta_2.txt.txt"
grep -c "^>" Fasta_2.txt.txt
```
Note: The script is from ChatGPT.
## 7. Run the script: bash script.sh
```
bash script.sh
```
The result is Fasta_1 has 11 sequences and Fasta_2 has 4 sequences.

