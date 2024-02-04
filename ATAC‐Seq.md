1. Download Raw FASTQ Files 
```bash
mkdir raw_fastq
cd raw_fastq
for i in SRR14105265 SRR16806812 SRR16807999 SRR16808953 ; do prefetch $i ; fasterq-dump -e 20 $i & done
```

2. QC on FASTQ Files
```bash
mkdir raw_qc
fastqc -t 8 *fastq -o raw_qc/
```

3. Files have Transposase sequences, so will need to be trimmed  
CTGTCTCTTATACACATCTCCGAGCCCACGAGAC is added to reverse, so shows up and must be trimmed from R1  
CTGTCTCTTATACACATCTGACGCTGCCGACGA is added to forward, so shows up and must be trimmed from R2
Remove CTGTCTCTTATACACATCT since it is in both 
```bash
mkdir ../trim_transposase
for i in *_1.fastq ; do cutadapt -j 24 -m 20 -q 20 -a CTGTCTCTTATACACATCT -A CTGTCTCTTATACACATCT -o ../trim_transposase/${i//_1/.trim_1} -p ../trim_transposase/${i//_1/.trim_2} $i ${i//_1/_2} ; done
```

4. HOMER for motifs and peak calling
```bash
mkdir 