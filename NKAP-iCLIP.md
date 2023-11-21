```bash
mkdir raw_fastq
cd raw_fastq
prefetch SRR7429514 -p
fasterq-dump SRR7429514 -e 24 -p
```

```bash
mkdir raw_qc
fastqc -t 2 *.fastq -o raw_qc
```

```bash
mkdir ../randomer_fastq
umi_tools extract -p NNXXXXNN -I SRR7429514_1.fastq --read2-in=SRR7429514_2.fastq -S ../randomer_fastq/SRR7429514.randomer_1.fastq --read2-out=../randomer_fastq/SRR7429514.randomer_2.fastq 
fastqc -t 2 ../randomer_fastq/*fastq -o ../randomer_fastq/randomer_qc
```

```bash
cutadapt -e 0.25 -g ATTG=^ATTG -o ../demultiplex_fastq/SRR7429514.{name}_1.fastq -p ../demultiplex_fastq/SRR7429514.{name}_2.fastq  SRR7429514.randomer_1.fastq SRR7429514.randomer_2.fastq
cutadapt -j 24 --trim-n -m 20 -q 20 -g "GATCGGAAGAGCACACGTCTGAACTCCAGTCACATCACGATCTCGTATGCCGTCTTCTGCTTGA{100}" -G "AGATCGGAAGAG" -o SRR7429514.trim_1.fastq -p SRR7429514.trim2_2.fastq SRR7429514.trim_1.fastq SRR7429514.trim_2.fastq
```