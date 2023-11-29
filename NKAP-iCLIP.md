1. Download iCLIP raw FASTQ reads [SRR7429514](https://www.ncbi.nlm.nih.gov/sra/?term=SRR7429514)
```bash
mkdir raw_fastq
cd raw_fastq
prefetch SRR7429514 -p
fasterq-dump SRR7429514 -e 24 -p
```

2. QC on FASTQ to check for adapters and unique molecular identifiers (UMI)
```bash
mkdir raw_qc
fastqc -t 2 *.fastq -o raw_qc
```
No UMIs/random barcoding listed in the paper/supplemental, but FASTQC indicates both  

3. Extract random barcode
```bash
mkdir ../randomer_fastq
umi_tools extract -p NNXXXXNNN -I SRR7429514_1.fastq --read2-in=SRR7429514_2.fastq -S ../randomer_fastq/SRR7429514.randomer_1.fastq --read2-out=../randomer_fastq/SRR7429514.randomer_2.fastq 
```

4. First filter reads without ATTG UMI, then trim adapters from 5' and 3', and finally filter for base quality and read length. QC on final trimmed files
```bash
cd ../randomer_fastq
mkdir ../umi_fastq ../trim_fastq ../trim_fastq/trim_qc

cutadapt -e 0.25 -g ATTG=^ATTG --interleaved SRR7429514.randomer_1.fastq SRR7429514.randomer_2.fastq | \
 cutadapt -j 24 --trim-n -m 20 -q 20 -g "CGGAAGAGCACACGTCTGAACTCCAGTCACATCACGATCTCGTATGCCGTCTTCTGCTTG" -G "AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT" --interleaved -o ../trim_fastq/SRR7429514.trim_1.fastq -p ../trim_fastq/SRR7429514.trim_2.fastq -

cd ../trim_fastq
fastqc -t 2 *fastq -o trim_qc
```

5. Align
```bash
mkdir ../align
ulimit -n 4096
STAR --readFilesIn SRR7429514.trim_1.fastq SRR7429514.trim_2.fastq --runThreadN 24 --outFileNamePrefix ../align/SRR7429514_ \
--genomeDir /data/programs/genome/star_genome/ --outFilterMultimapNmax 1 \
--outSAMtype BAM SortedByCoordinate --outBAMsortingThreadN 24 --limitBAMsortRAM 30000000000
```

6. Deduplication
```bash