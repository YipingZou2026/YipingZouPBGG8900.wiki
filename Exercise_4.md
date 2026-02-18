# # Sequence QC Lab
## ## 1. Run multiqc on last weeks data.
```
ml spider multiqc
ml MultiQC/1.20-foss-2023a
multiqc .
```
## ## 2. Export the multiqc report to you local computer.
```
WinScp /scratch/yz44311/multiqc_report.html to desktop
```
## ## 3. Download the data for genome assembly from the following link:[NCBI Link](https://www.ncbi.nlm.nih.gov/sra/?term=SRP511807)3. Download the data for genome assembly from the following link:[NCBI Link](https://www.ncbi.nlm.nih.gov/sra/?term=SRP511807)
```
nano class_rosa_data.txt

SRX24805347
SRX24803190
SRX24803145
```
```
nano class_rosa_data.sbatch




