## 6. Loading the program "Blast"
```
ml BLAST+
blastp -version
```
BLAST+ was loaded on the GACRC teaching cluster using the module system.
```
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
gunzip zebrafish.1.protein.faa.gz
```
Zebrafish protein sequences were downloaded from OSF and decompressed.
## 7.Make database for blast. [Sapelo2 link](https://wiki.gacrc.uga.edu/wiki/BLAST_Databases-Sapelo2)
```
makeblastdb -in zebrafish.1.protein.faa -dbtype prot -out zebrafish_db
```
A protein BLAST database was constructed from the zebrafish protein FASTA file.
The database files (.pin, .psq, .phr) were successfully generated.
## 8.Run blast to compare "mgProteome.fasta" peptide sequence to Zebrafish database.
```
cp /work/pbgg8900/instructor_data/mgProteome.fasta .
```
The peptide sequences were copied to the working directory.
```
blastp -query mgProteome.fasta -db zebrafish_db -out mg_vs_zebrafish.blastp.out -evalue 1e-5 -outfmt 6 -num_threads 4
```
BLASTP was used to compare the peptide sequences against the zebrafish protein database.
## 9. Discussion




