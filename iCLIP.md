1. Download iCLIP-Seq raw FASTQ reads from Gene Expression Omnibus (GEO).  
[NKAP iCLIP](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=PRJNA477937&o=acc_s%3Aa): SRR7429514

        mkdir raw_fastq
        cd raw_fastq
        prefetch SRR7429514
        fasterq-dump SRR7429514

2. QC on FASTQ to check for adapters and unique molecular identifiers (UMI)

        mkdir raw_qc
        fastqc -t 2 *fastq -o raw_qc/

3. Trimming From QC  
a. UMI on Read 1 to de-duplicate.  

        umi_tools extract -I SRR7429514_1.fastq -S SRR7429514_1.umi.fastq -p NNXXXXNN --read2-in=SRR7429514_2.fastq --read2-out=SRR7429514_2.umi.fastq  
b. Adapters

        cutadapt --trim-n -m 20 -q 20 -j 24 -o SRR7429514_1.trim.fastq -p SRR7429514_2.trim.fastq SRR7429514_1.fastq SRR7429514_1.fastq

4. Alignment

5. HOMER Peak Calling: Tag Directory
```bash
mkdir ../tag_dir
makeTagDirectory ../tag_dir/SRR7429514 SRR7429514.sortedByCoord.out.bam
```