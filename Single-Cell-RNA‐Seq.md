1. Download Single Cell RNA-Seq raw FASTQ reads from Gene Expression Omnibus (GEO).
 * [GSE85241](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=PRJNA337935&o=acc_s%3Aa) 32 files, ~1Gb each, 35Gb total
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
for i in *_1.fastq 
do
    umi_tools whitelist -I $i -p CCCCCCCCNNNN -S ../umi_info/${i%_1.fastq}_whitelist.txt -L ../umi_info/${i%_1.fastq}.log
    umi_tools extract -p CCCCCCCCNNNN -I $i --read2-in=${i%_1.fastq}_2.fastq --whitelist=../umi_info/${i%_1.fastq}_whitelist.txt \
        -L ../umi_fastq/${i%_1.fastq}.log --read2-stdout > ../umi_fastq/${i%_1.fastq}.fastq &
done
```

4. Align FASTQ files to genome, not allowing multi-mapping
```bash
mkdir ../raw_align
ulimit -n 4096
for file in *fastq
do
    STAR --readFilesIn $file --outFileNamePrefix ../raw_align/${file%.fastq}_ \
        --genomeDir /data/programs/genome/star_genome/ --genomeLoad LoadAndKeep --outFilterMultimapNmax 1 --runThreadN 24 \
        --outSAMtype BAM SortedByCoordinate --outBAMsortingThreadN 24 --limitBAMsortRAM 30000000000
done
```

5. Check for strandedness in BAM files
```bash
for i in *bam ; do echo $i ; infer_experiment.py -i $i -r /data/programs/genome/GTFfile/gencode.v38.annotation.gene.bed ; done
```
Output looks like this, indicating forward strandedness:
```bash
Fraction of reads failed to determine: 0.1702
Fraction of reads explained by "++,--": 0.7984
Fraction of reads explained by "+-,-+": 0.0314
```

6. Quantify mapped stranded reads, output in BAM format, resort and index
```bash
mkdir ../quantify_align
cd ../raw_align
featureCounts *.bam -a /data/programs/genome/GTFfile/gencode.v38.annotation.gtf -R BAM -T 24 -s 1 -o ../quantify_align/gene_counts
cd ../quantify_align
mkdir ../sorted_quantify_align
for file in *bam ; do samtools sort -@ 24 $file -o ../sorted_quantify_align/${file%_*}.quantified.sorted.bam ; samtools index -@ 24 ../sorted_quantify_align/${file%_*}.quantified.sorted.bam ../sorted_quantify_align/${file%_*}.quantified.sorted.bam.bai ; done
```

7. Process UMI to finish count matrices
```bash
mkdir ../count_matrices
cd ../sorted_quantify_align
for file in *bam ; do umi_tools count --per-gene --gene-tag=XT --assigned-status-tag=XS --per-cell --wide-format-cell-counts -I $file -S ../count_matrices/${file%.quantified*}.counts.tsv ; done
```

8. Run R Files
 * [SingleCellMatrixAnalysis.R](https://github.com/joz001/various-bioinformatics-projects/blob/main/R-Code/SingleCellMatrixAnalysis.R)
   * Generates unnormalized gene counts for each unique cell with >= 6000 reads over multiple sequencing files.
 * [tSNE.R](https://github.com/joz001/various-bioinformatics-projects/blob/main/R-Code/tSNE.R)
   * Normalize gene counts to 6000 reads per cell, then produces t-SNE visualization for the cells.

t-SNE is non-deterministic, meaning each reproduction yields slightly different results. However, multiple t-SNE replicates of this data produces the same general groups.

# Paper Results:
<img src="https://github.com/joz001/various-bioinformatics-projects/assets/81782515/42873961-8f23-422b-b00c-a11ef8ff7eaa" width="800">

# Reproduced Results:  
<img src="https://github.com/joz001/various-bioinformatics-projects/assets/81782515/d0cf88ef-9dd1-47ef-ad0b-8aac8f6cf559" width="400">
<img src="https://github.com/joz001/various-bioinformatics-projects/assets/81782515/8d2d2f8c-eb38-42c0-9b8e-a6c56c97b928" width="400">
<img src="https://github.com/joz001/various-bioinformatics-projects/assets/81782515/50ea4de9-328a-412a-af51-5ea07d27d7d2" width="800">