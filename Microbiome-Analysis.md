1. Download FASTQ files [SRA Run Selector](https://www.ncbi.nlm.nih.gov/Traces/study/?query_key=28&WebEnv=MCID_65580c04c08cc10b7046f288&o=acc_s%3Aa)  
```bash
mkdir raw_fastq
cd raw_fastq
for i in SRR23354{681..730} ; do prefetch $i ; fasterq-dump $i -e 20 & done
```

2. QC on raw sequencing files to check for quality
```bash
mkdir raw_qc
fastqc -t 24 *fastq -o raw_qc
```