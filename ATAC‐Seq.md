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

3. Files have 
```bash
CTGTCTCTTATACACATCTCCGAGCCCACGAGAC is added to reverse, so shows up and must be trimmed from R1
CTGTCTCTTATACACATCTGACGCTGCCGACGA is added to forward, so shows up and must be trimmed from R2

```