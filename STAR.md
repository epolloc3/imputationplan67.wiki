STAR index script

```
#!/bin/bash
#SBATCH --job-name=star1
#SBATCH -A ACF-UTK0171
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=48G
#SBATCH --partition=condo-trowan1
#SBATCH --time=8:00:00
#SBATCH --error=job.e%J
#SBATCH --output=job.o%J
#SBATCH --qos=condo
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=epolloc3@vols.utk.edu

set -euo pipefail
export OMP_NUM_THREADS="${SLURM_CPUS_PER_TASK}"

eval "$(conda shell.bash hook)"
conda activate rnaseq

REF_DIR="/lustre/isaac24/scratch/epolloc3/rna/reference/ncbi_dataset/data/GCF_002263795.3"
FASTA="$(find "$REF_DIR" -maxdepth 1 -type f -name '*.fna' -print -quit)"
GTF="$REF_DIR/genomic.gtf"

if [[ -z "$FASTA" || ! -r "$GTF" ]]; then
    echo "Could not find a readable FASTA or GTF in $REF_DIR" >&2
    exit 1
fi

mkdir -p Star_index

STAR \
  --runThreadN "$SLURM_CPUS_PER_TASK" \
  --runMode genomeGenerate \
  --genomeDir ./Star_index \
  --genomeFastaFiles "$FASTA" \
  --sjdbGTFfile "$GTF" \
  --sjdbOverhang 99
```
Star count script

```
