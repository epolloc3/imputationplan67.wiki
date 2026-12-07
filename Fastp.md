sbatch script for fast p: 

```
!/bin/bash
#SBATCH --job-name=fastplong
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH --account=ACF-UTK0171
#SBATCH --partition=condo-trowan1
#SBATCH --qos=condo
#SBATCH --time=24:00:00
#SBATCH --error=job.e%J
#SBATCH --output=job.o%J
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=epolloc3@vols.utk.edu

set -euo pipefail

eval "$(conda shell.bash hook)"
conda activate rnaseq

export OMP_NUM_THREADS="$SLURM_CPUS_PER_TASK"

OUTDIR="../fastp_out"
mkdir -p "$OUTDIR"

shopt -s nullglob
R1_FILES=(../fastq/*_R1_001.fastq.gz)

if (( ${#R1_FILES[@]} == 0 )); then
    echo "No R1 files found at ../fastq/*_R1_001.fastq.gz" >&2
    exit 1
fi

for R1 in "${R1_FILES[@]}"; do
    prefix="${R1%_R1_001.fastq.gz}"
    R2="${prefix}_R2_001.fastq.gz"
    sample="$(basename "$prefix")"

    if [[ ! -f "$R2" ]]; then
        echo "Matching R2 file not found: $R2" >&2
        exit 1
    fi

    fastp \
	--in1 "$R1" \
        --out1 "$OUTDIR/${sample}_R1.trimmed.fastq.gz" \
        --in2 "$R2" \
        --out2 "$OUTDIR/${sample}_R2.trimmed.fastq.gz" \
        --detect_adapter_for_pe \
        --thread "$SLURM_CPUS_PER_TASK" \
        --json "$OUTDIR/${sample}.fastp.json" \
        --html "$OUTDIR/${sample}.fastp.html"
done

```
```
cd fastp_out
```
now run multiqc on those files
```
multiqc .
```
