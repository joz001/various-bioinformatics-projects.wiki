1. Download iCLIP-Seq raw FASTQ reads from Gene Expression Omnibus (GEO).  
[NKAP iCLIP](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=PRJNA477937&o=acc_s%3Aa): SRR7429514
```bash
mkdir raw_fastq
cd raw_fastq
prefetch SRR7429514
fasterq-dump SRR7429514
```
2. QC on FASTQ to check for adapters
```bash
mkdir raw_qc
fastqc -t 2 *fastq -o raw_qc/
```
3. Trimming
```bash
cutadapt --trim-n -m 20 -q 20 -j 24 -o SRR7429514_1.trim.fastq -p SRR7429514_2.trim.fastq SRR7429514_1.fastq SRR7429514_1.fastq
```