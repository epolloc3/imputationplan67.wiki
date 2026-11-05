make directory in 00_impute_samples 
```
mkdir 00_fastp
cd 00_fastp
```
Run all files through fastp 
```
for R1 in ../*_R1_001.fastq.gz
do
    basename=$(echo "$R1" | sed 's/_R1_001.fastq.gz//')
    echo $R1
    echo $basename


    fastp   --in1 ${basename}_R1_001.fastq.gz \
        --out1 ${basename}_R1.trimmed.fastq.gz \
        --in2 ${basename}_R2_001.fastq.gz \
        --out2 ${basename}_R2.trimmed.fastq.gz \
        --detect_adapter_for_pe \
        --thread 2 \
        --json ${basename}.fastp.json \
        --html ${basename}.fastp.html
    
done
```
this will output json files. symbolically link them to our 00_fastp directory

```
cd 00_fastp
ln -s ../*json 
```
now run multiqc on those files
```
multiqc .
```