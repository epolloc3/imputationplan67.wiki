Running fast q in scratch and then moving results to my directory: 

```
/lustre/isaac24/proj/UTK0171/epolloc3
```
working directory
```
/lustre/isaac24/scratch/epolloc3/a_ascolese_3prime_rnaseq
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

