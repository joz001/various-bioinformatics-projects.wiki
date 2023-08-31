1. Download RNA-Seq raw FASTQ reads from Gene Expression Omnibus (GEO).  
NKAP Knockdown accessions: SRR18327220, SRR18327229, SRR18327230  
CTRL Knockdown accessions: SRR18327223, SRR18327224, SRR18327225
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

3. Align FASTQ files to genome
```bash
mkdir ../raw_align
for file in *_1.fastq ; do \
STAR --readFilesIn ${file%_1.fastq}_1.fastq ${file%_1.fastq}_2.fastq \
--runThreadN 24 --outFileNamePrefix ../raw_align/${file%_1.fastq}_ \
--genomeDir /data/programs/genome/star_genome/ --genomeLoad LoadAndKeep \
--outSAMtype BAM SortedByCoordinate --outBAMsortingThreadN 24 --limitBAMsortRAM 30000000000; done
```

4. Sort and Index BAM files
```bash
cd ../raw_align
mkdir ../sorted_align
for bam in *bam ; do samtools sort -@ 24 $bam -o ../sorted_align/${bam%_Aligned.out.bam}.sorted.bam ; samtools index ../sorted_align/${bam%_Aligned.out.bam}.sorted.bam ; done
```

5. Quantify gene expression
```bash
mkdir ../gene_counts
cd ../sorted_align
featureCounts -a /data/programs/genome/GTFfile/gencode.v38.annotation.gtf -p -s 2 -T 24 -o ../gene_counts/nkap_rnaseq_counts *bam 
```

6. Run Various R Files (Must be in order)
   * [DESeq.R](https://github.com/joz001/various-bioinformatics-projects/blob/main/RNA-Seq/DESeq.R)
      * Run DESeq2 on featureCount output to check for differentially expressed genes
   * [VolcanoPlot.R](https://github.com/joz001/various-bioinformatics-projects/blob/main/RNA-Seq/VolcanoPlot.R)
      * Visualize the expressions for all genes in a volcano plot
   * [GeneOntology.R](https://github.com/joz001/various-bioinformatics-projects/blob/main/RNA-Seq/GeneOntology.R)
      * Run enrichGO on the up-regulated (red in volcano plot), down-regulated (blue in volcano plot) or both (red and blue) to determine pathways affected by treatment 