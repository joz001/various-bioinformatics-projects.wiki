1. Download raw FASTQ sequences  
[GSE109026](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE109026)
```bash
mkdir raw_fastq
cd raw_fastq
for i in SRR75867{50..53} ; do prefetch $i ; fasterq-dump -e 10 & ; done
```

2. Perform QC on raw FASTQ
```bash
mkdir raw_qc
fastqc -t 4 *fastq -o raw_qc
```

3. Modify reads for barcode and UMI
```bash
mkdir ../umi_fastq
cd ../umi_fastq
umi_tools extract -I SRR7586750.fastq -p NNNNNXXXXXX -S ../umi_fastq/SRR7586750.NNNNNGCGGAC.fastq 
umi_tools extract -I SRR7586751.fastq -p NNNNNXXXXXX -S ../umi_fastq/SRR7586751.NNNNNTTTCAC.fastq
umi_tools extract -I SRR7586752.fastq -p NNNNNXXXXXX -S ../umi_fastq/SRR7586752.NNNNNGGCCAC.fastq
umi_tools extract -I SRR7586753.fastq -p NNNNNXXXXXX -S ../umi_fastq/SRR7586753.NNNNNCGAAAC.fastq
```

4. Trim barcode and last low quality nucleotide, then check QC again
```bash
mkdir umi_qc
cutadapt -j 24 -g ^GCGGAC -u -1 SRR7586750.NNNNNGCGGAC.fastq | cutadapt -a AGATCGGAAGAG -q 20 -m 20 -o SRR7586750.trim.fastq - 
cutadapt -j 24 -g ^TTTCAC -u -1 SRR7586751.NNNNNTTTCAC.fastq | cutadapt -a AGATCGGAAGAG -q 20 -m 20 -o SRR7586751.trim.fastq -
cutadapt -j 24 -g ^GGCCAC -u -1 SRR7586752.NNNNNGGCCAC.fastq | cutadapt -a AGATCGGAAGAG -q 20 -m 20 -o SRR7586752.trim.fastq - 
cutadapt -j 24 -g ^CGAAAC -u -1 SRR7586753.NNNNNCGAAAC.fastq | cutadapt -a AGATCGGAAGAG -q 20 -m 20 -o SRR7586753.trim.fastq -
fastqc -t 4 *trim.fastq -o trim_qc
```