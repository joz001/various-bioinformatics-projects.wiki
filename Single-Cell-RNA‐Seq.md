1. Download Single Cell RNA-Seq raw FASTQ reads from Gene Expression Omnibus (GEO).  
[GSE85241](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=PRJNA337935&o=acc_s%3Aa) 32 files, ~1Gb each, 35Gb total
```bash
mkdir raw_fastq
cd raw_fastq
for i in `seq 787 818` ; do prefetch SRR4003$i ; fasterq-dump SRR4003$i & done
```

2. QC on FASTQ files
```bash
mkdir raw_qc
fastqc -t 24 *fastq -o raw_qc
```