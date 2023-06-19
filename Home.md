# KBKen: Kraken & Bracken to Phyloseq object

## Introduction
KBKen is a step-by-step workflow for converting the Kraken/Bracken species abundance table into a [phyloseq object](https://joey711.github.io/phyloseq/).

## Step-by-step workflow:

1. Run Kraken2 on all the samples.
> > ```
kraken2
    --db DB
    --threads 30 
    --output SampleA.output 
    --report SampleA.report 
    --memory-mapping 
    --paired 
    SampleA_R1.fastq.gz SampleA_R2.fastq.gz"
```
> Running kraken2 on a list of samples.
```
for i in $(cat list);do kraken2 --db DB --threads 30 --output ${i}.output --report ${i}.report --memory-mapping --paired ${i}_R1.fastq.gz ${i}_R2.fastq.gz
```
