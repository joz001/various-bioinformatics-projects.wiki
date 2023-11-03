1. Download ATAC-Seq raw FASTQ reads from Gene Expression Omnibus (GEO).
siControl: SRR11292338, SRR11292339, SRR11292340
siFra-1: SRR11292341, SRR11292342, SRR11292343
```bash
mkdir raw_fastq
cd raw_fastq
for file in SRR112923{38..43} ; do prefetch $file ; fasterq-dump $file & done
```

2. QC on raw FASTQ reads
```bash
mkdir raw_qc
fastqc -t 12 *fastq -o raw_qc
```
Illumina Universal Adapters are found and need to be trimmed
3. Trimming adapter and poor quality reads
```bash
mkdir ../trim_fastq
for file in *_1.fastq ; do cutadapt -j 24 -a AGATCGGAAGAGX -A AGATCGGAAGAGX -m 20 --trim-n -q 20 -o ../trim_fastq/${file%_1.fastq}.trim_1.fastq -p ../trim_fastq/${file%_1.fastq}.trim_2.fastq $file ${file%_1.fastq}_2.fastq ; done
```

4. QC on trimmed FASTQ reads
```bash
cd ../trim_fastq
mkdir trim_qc
fastqc -t 12 *fastq -o trim_qc
```

5. Align to genome
```bash
ulimit -n 4096
mkdir ../align
for file in *_1.fastq ; do \
STAR --readFilesIn ${file%.trim_1.fastq}_1.fastq ${file%.trim_1.fastq}_2.fastq --outFileNamePrefix ../align/${file%_1.fastq}_ \
--runThreadN 24 --genomeDir /data/programs/genome/star_genome/ --genomeLoad LoadAndKeep --outFilterMultimapNmax 1 \
--outSAMtype BAM SortedByCoordinate --outBAMsortingThreadN 24 --limitBAMsortRAM 30000000000; done
```