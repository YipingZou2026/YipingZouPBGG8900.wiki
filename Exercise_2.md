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
BLASTP analysis revealed that multiple peptide sequences from mgProteome.fasta showed significant similarity to zebrafish proteins. For example, MG_002 matched several zebrafish RefSeq proteins (e.g., NP_997830.1) with sequence identity around 40–50% and E-values on the order of 10⁻⁹, indicating strong homology.
## 10. Run the same commands using program "Diamond".
```
ml DIAMOND/2.1.15-GCC-13.3.0
diamond version
```
DIAMOND was loaded using the module system.
```
diamond makedb --in zebrafish.1.protein.faa -d zebrafish_dmnd
```
A DIAMOND protein database was constructed using the same zebrafish protein FASTA file.
```
diamond blastp -q mgProteome.fasta -d zebrafish_dmnd -o mg_vs_zebrafish.diamond.out  -e 1e-5 -f 6 -p 4
```
DIAMOND BLASTP was performed using the same query sequences and parameters as BLASTP.




