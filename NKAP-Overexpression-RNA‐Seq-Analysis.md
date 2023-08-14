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

4. Align FASTQ files to genome
```bash
mkdir ../align
for file in `ls *_1.fastq` ; do \
STAR --readFilesIn ${file%_1.fastq}_1.fastq ${file%_1.fastq}_2.fastq \
--runThreadN 24 --outFileNamePrefix ../align/${file%_1.fastq}_ \
--genomeDir /data/programs/genome/star_genome/ --genomeLoad LoadAndKeep \
--outSAMtype BAM Unsorted ; done
```

5. Sort and Index BAM files
```bash
cd ../align
mkdir ../sorted_align
for bam in *bam ; do samtools sort -@ 24 $bam -o sorted_align/${bam%bam}.sorted.bam ; samtools index ${bam%bam}.sorted.bam ; done
```

5. Quantify gene expression
```bash
mkdir ../gene_counts
cd ../raw_align
featureCounts -a /data/programs/genome/GTFfile/gencode.v38.annotation.gtf -p 