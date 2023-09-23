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

3. Determine enriched cell barcodes and extract them ; read 1 is no longer needed
```bash
mkdir ../umi_info
mkdir ../umi_fastq
for i in *_1.fastq ; do umi_tools whitelist -I $i -p NNNNCCCCCCCC -S ../umi_info/${i%_1.fastq}_whitelist.txt -L ../umi_info/${i%_1.fastq}.log & done
for i in *_1.fastq ; do umi_tools extract -p NNNNCCCCCCCC -I $i --read2-in=${i%_1.fastq}_2.fastq --whitelist=../umi_info/${i%_1.fastq}_whitelist.txt -L ../umi_fastq/${i%_1.fastq}.log --read2-stdout > ../umi_fastq/${i%_1.fastq}.fastq & done
```


3. Align FASTQ files to genome
```bash
mkdir ../raw_align
ulimit -n 4096
for file in *.fastq ; do \
STAR --readFilesIn $file --runThreadN 24 --outFileNamePrefix ../raw_align/${file%.fastq}_ \
--genomeDir /data/programs/genome/star_genome/ --genomeLoad LoadAndKeep \
--outSAMtype BAM SortedByCoordinate --outBAMsortingThreadN 24 --limitBAMsortRAM 30000000000 ; done
```