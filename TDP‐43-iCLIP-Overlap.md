1. Download iCLIP-Seq raw FASTQ reads from Gene Expression Omnibus (GEO).  
[H9](https://trace.ncbi.nlm.nih.gov/Traces/index.html?view=run_browser&acc=SRR4044755&display=metadata): SRR4044755
[SH-SY5Y](https://trace.ncbi.nlm.nih.gov/Traces/?view=run_browser&acc=ERR039855&display=metadata): ERR039855
[293HEK FlipIn](https://trace.ncbi.nlm.nih.gov/Traces/index.html?view=run_browser&acc=ERR9192743&display=metadata): ERR9192743
```bash
mkdir raw_fastq
cd raw_fastq
prefetch SRR4044755 ERR039855 ERR9192743 
fasterq-dump SRR4044755 ERR039855 ERR9192743
```

2. QC on FASTQ to check for adapters and unique molecular identifiers (UMI)
```bash
mkdir raw_qc
fastqc -t 3 *fastq -o raw_qc/
```
From fastqc and paper supplemental, each file has its own preprocessing

3. Process UMI to de-duplicate.
```bash
mkdir ../trim_fastq
umi_tools extract -I SRR4044755.fastq -p NNNXXXXNN -S ../trim_fastq/SRR4044755.NNNGGTTNN.fastq
umi_tools extract -I ERR039855.fastq -p XXNNN -S ../trim_fastq/ERR039855.CANNN_CC.fastq
```

4. Since not separating by barcodes, remove barcode XX from 5' and any 3' adapters 
```bash
cd ../trim_fastq
cutadapt -j 24 -g ^GGTT -o SRR4044755.trimmed.fastq SRR4044755.NNNGGTTNN.fastq
cutadapt -j 24 -g ^CA -a CC$ -o ERR039855.trimmed.fastq ERR039855.CANNN_CC.fastq
cutadapt -j 24 -q 10 -m 18 -a AGATCGGAAGAGC -o ERR9192743.trimmed.fastq ../raw_fastq/ERR9192743.fastq # from their github https://github.com/ulelab/tdp43-mutants/blob/main/quantseq/Snakefile
mkdir trim_qc
fastqc *trimmed.fastq -o trim_qc/
```

4. Alignment
```bash
mkdir ../align
ulimit -n 4096
for file in *trimmed.fastq ; do STAR --readFilesIn $file --runThreadN 24 --outFileNamePrefix ../align/${file%.trimmed.fastq}_ \
--genomeDir /data/programs/genome/star_genome/ --genomeLoad LoadAndKeep --outFilterMultimapNmax 1 \
--outSAMtype BAM SortedByCoordinate --outBAMsortingThreadN 24 --limitBAMsortRAM 30000000000 ; done
```

5. Deduplication of reads
```bash
cd ../align
for bam in *bam ; do samtools index -@ 24 $bam ; done
mkdir ../dedup_align
for file in SRR4044755 ERR9192743 ; do umi_tools dedup -I ${file}_Aligned.sortedByCoord.out.bam -S ../dedup_align/${file%_*}.dedup.sorted.bam ; done
```

6. TPM calculations
```bash
cd ../dedup_align
mkdir ../tpms
TPMCalculator -d . -g /data/programs/genome/GTFfile/gencode.v38.annotation.gtf
mv *genes* ../tpms/
```

7. Intersect files to find common regions
```bash
mkdir overlapping_genes
bedtools intersect -a SRR4044755.dedup.sorted.bam -b ERR039855.dedup.sorted.bam | bedtools intersect -a stdin -b ERR9192743_Aligned.sortedByCoord.out.bam | samtools sort -@ 24 -o ../overlapping_genes/overlap.sorted.bam
```

HOMER Peak Calling & Peak Annotation
```bash
cd ../overlapping_genes
mkdir ../homer
makeTagDirectory ../homer/overlap_tags/ overlap.sorted.bam
cd ../homer/overlap_tags
findPeaks overlap_tags -style clip -o overlapping_peaks.txt
annotatePeaks.pl overlapping_peaks.txt hg38 -annStats overlapping_annotations_stats.txt > overlapping_annotations.txt
```