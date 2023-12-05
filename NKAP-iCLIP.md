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
No UMIs/barcodes listed in the paper/supplemental, but FASTQC indicates both. Guessing format is NNATTGNNN where N are UMI 

3. Extract barcode
```bash
mkdir ../randomer_fastq
umi_tools extract -p NNXXXXNNN -I SRR7429514_1.fastq --read2-in=SRR7429514_2.fastq -S ../randomer_fastq/SRR7429514.randomer_1.fastq --read2-out=../randomer_fastq/SRR7429514.randomer_2.fastq 
```

4. First filter out reads without ATTG barcode, then trim adapters from 5', and finally filter for base quality and read length. QC on final trimmed files
```bash
cd ../randomer_fastq
mkdir ../trim_fastq ../trim_fastq/trim_qc

cutadapt -e 0.25 -g ATTG=^ATTG --interleaved SRR7429514.randomer_1.fastq SRR7429514.randomer_2.fastq | \
 cutadapt -j 24 --trim-n -m 20 -q 20 -g "CGGAAGAGCACACGTCTGAACTCCAGTCACATCACGATCTCGTATGCCGTCTTCTGCTTG" -G "AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT" --interleaved - | \
 cutadapt -j 24 -m 20 -g A{30} -G A{30} -o ../trim_fastq/SRR7429514.trim_1.fastq -p ../trim_fastq/SRR7429514.trim_2.fastq --interleaved -

cd ../trim_fastq
fastqc -t 2 *fastq -o trim_qc
```

5. Align to human reference genome
```bash
mkdir ../align
ulimit -n 4096
STAR --readFilesIn SRR7429514.trim_1.fastq SRR7429514.trim_2.fastq --outFileNamePrefix ../align/SRR7429514_ \
--genomeDir /data/programs/genome/star_genome/ --outFilterMultimapNmax 1  --runThreadN 24 --genomeLoad LoadAndKeep \
--outSAMtype BAM SortedByCoordinate --outBAMsortingThreadN 24 --limitBAMsortRAM 30000000000
```

6. De-duplication based on UMIs and index de-duplicated bam file 
```bash
cd ../align
samtools index -@ 24 SRR7429514_Aligned.sortedByCoord.out.bam
umi_tools dedup --paired -I SRR7429514_Aligned.sortedByCoord.out.bam -S SRR7429514_Aligned.dedup.sorted.bam
samtools index -@ 24 SRR7429514_Aligned.dedup.sorted.bam
```

7. Call peaks and annotate them
```bash
mkdir ../peak_calling
makeTagDirectory ../peak_calling/tags/ SRR7429514_Aligned.dedup.sorted.bam
cd ../peak_calling
findPeaks tags/ -style clip -o nkap_iclip_peaks.txt
annotatePeaks.pl nkap_iclip_peaks.txt hg38 > nkap_iclip_peaks_annotated.txt
findMotifsGenome.pl nkap_iclip_peaks.txt hg38 nkap_motifs/ -rna
```