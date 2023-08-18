1. Download RNA-Seq raw FASTQ reads from Gene Expression Omnibus (GEO).

NKAP overexpression accessions: SRR18327220, SRR18327229, SRR18327230

CTRL overexpression accessions: SRR18327223, SRR18327224, SRR18327225
```bash
mkdir raw_fastq
cd raw_fastq
for i in 20 23 24 25 29 30 ; do prefetch SRR183272$i ; fasterq-dump SRR183272$i ; done
```

2. QC on FASTQ files
```bash
mkdir raw_qc
fastqc -t 12 *fastq -o raw_qc
```

3. Trim for quality, minimum length 20, and remove flanking N 
```bash
mkdir ../trim_fastq
mkdir ../trim_fastq/trim_qc
for file in `ls *_1.fastq` ; do cutadapt -j 24 -q 20 --trim-n -m 20 -o ../trim_fastq/${file%_1.fastq}_1.trim.fastq -p ../trim_fastq/${file%_1.fastq}_2.trim.fastq $file ${file%_1.fastq}_2.fastq ; done ; fastqc -t 12 ../trim_fastq/*fastq -o ../trim_fastq/trim_qc/
```

4. Align FASTQ files to genome
```bash
mkdir ../raw_align
for file in `ls *_1.fastq` ; do \
STAR --readFilesIn ${file%_1.fastq}_1.fastq ${file%_1.fastq}_2.fastq \
--runThreadN 24 --outFileNamePrefix ../raw_align/${file%_1.fastq}_ \
--genomeDir /data/programs/genome/star_genome/ --genomeLoad LoadAndKeep \
--outSAMtype BAM Unsorted ; done
```

5. Sort and Index BAM files
```bash
cd ../raw_align
mkdir ../sorted_align
for bam in *bam ; do samtools sort -@ 24 $bam -o ../sorted_align/${bam%_Aligned.out.bam}.sorted.bam ; samtools index ../sorted_align/${bam%_Aligned.out.bam}.sorted.bam ; done
```

5. Quantify gene expression
```bash
mkdir ../gene_counts
cd ../sorted_align
featureCounts -a /data/programs/genome/GTFfile/gencode.v38.annotation.gtf -p -s 2 -T 24 -o ../gene_counts/nkap_rnaseq_counts_trimmed *bam 
```