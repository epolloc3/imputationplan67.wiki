Running fast q in scratch and then moving results to my directory: 

```
/lustre/isaac24/proj/UTK0171/epolloc3
```
working directory
```
/lustre/isaac24/scratch/epolloc3/a_ascolese_3prime_rnaseq
```

create3 folder to hold labwork in scratch
```
mkdir 00_impute_samples
```
symbolically link files into 00_impute_samples
```
for file in /lustre/isaac24/proj/UTK0171/multiomics_data/a_ascolese_3prime_rnaseq/*fastq.gz
 do
 echo $file
 ln -s $file .
 done
```

make conda enviroment 
```
conda create --name rna
```
activate env
```
conda activate rna
```
install packages for qc 
```
conda install bioconda::fastqc bioconda::multiqc bioconda::bwa-mem2 bioconda::fastp bioconda::samtools 
```

# Fast qc:

in scratch, samples for imputation were in this path: 
```
/lustre/isaac24/scratch/epolloc3/00_impute_samples/
```

make directory for fast qc 

```
mkdir fastqc
```

write a for loop to run fast qc on all of the samples in 00_impute_samples
```
for file in *fastq.gz
do
    fastqc -t 2 $file
done
```
run multiqc 

```
multiqc . 
```
# Initial Results
