# # Run the Fastqc on the SRR7774156_2.fastq file using nano script and submit is as a batch

```
nano script.sh
```
# # 
```
#!/bin/bash
#SBATCH --job-name=fastqc_7774156_2
#SBATCH --partition=batch
#SBATCH --output=fastqc_7774156_2_%j.out
#SBATCH --error=fastqc_7774156_2_%j.err
#SBATCH --time=08:00:00
#SBATCH --cpus-per-task=2
#SBATCH --mem=4G
#SBATCH --ntasks=1
#SBATCH --mail-user=yz44311@uga.edu

cd /scratch/yz44311/Exercise_3_SRA

module purge
module load FastQC/0.12.1-Java-11

mkdir -p results
fastqc -t /scratch/yz44311/Exercise_3_SRA  results SRR7774156_2.fastq
```
## Run the sbatch
``
sbatch script.sh
``