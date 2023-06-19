# KBKen: Kraken & Bracken to Phyloseq object

## Introduction
KBKen is a step-by-step workflow for converting the Kraken/Bracken species abundance table into a [phyloseq object](https://joey711.github.io/phyloseq/).

## Step-by-step workflow:
Assume you have a list of samples with paired-end sequences of read-length 100. For the given list of **Sample-names** we would like to create a phyloseq object consisting of species abundance, taxonomy and metadata of each sample.

**List of Samples:**
| Sample-names | Forward-reads | Reverse-reads| 
|:--- |:---|:---|
|sampleA| sampleA_R1.fastq.gz| sampleA_R2.fastq.gz|
|sampleB| sampleB_R1.fastq.gz| sampleB_R2.fastq.gz|
|sampleC| sampleC_R1.fastq.gz| sampleC_R2.fastq.gz|

To convert the abundance table to phyloseq object follow the following steps:

1. **Run [Kraken2](https://github.com/DerrickWood/kraken2)** on the list of samples (one sample per row) to estimate `species` abundance per sample.
```
for i in $(cat list);do kraken2 --db DB --threads 30 --output ${i}.output --report ${i}.kreport --memory-mapping --paired ${i}_R1.fastq.gz ${i}_R2.fastq.gz
```
2. **Run [bracken](https://github.com/jenniferlu717/Bracken)** using the same `DB` (used in Kraken) to re-estimate the `species` abundance per sample.
Note: 
```
for i in $(cat list); do bracken -d DB -i ${i}.report -o ${i}.bracken.txt -w ${i}.breport -r 100 -l S
```

3. **Combine reports:** Use [combine_kreports.py](https://github.com/jenniferlu717/KrakenTools#combine_kreportspy) to combine reports from kraken(`--report`) and bracken(`-w`) report and [combine_bracken_outputs.py](https://github.com/jenniferlu717/Bracken/tree/master/analysis_scripts/) to merge bracken abundance table (`-o`).

```
##kraken2-reports
combine_kreports.py -r *.kreport -o combined_kreports.txt

##Bracken-reports in Kraken format.
combine_kreports.py -r *.breport -o combined_breports.txt

##Bracken-output
combine_bracken_outputs.py --files *.bracken.txt -o combined.bracken.txt
```

4. **Extract the species abundance** from `combined_kreports.txt` and `combined_breports.txt` using script [extract_report.py](https://github.com/SumeetTiwari07/KBKen/blob/main/extract_report.py)
```
#For kraken: combined_kreports.txt
python3 extract_report.py -i combined_kreports.txt -o k_abundance.txt

#For bracken: combined_breports.txt
python3 extract_report.py -i combined_breports.txt -o b_abundance.txt
```

5. **Convert abundance table into phyloseq object**: 

