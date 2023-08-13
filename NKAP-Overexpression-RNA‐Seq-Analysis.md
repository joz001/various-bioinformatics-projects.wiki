1. Download RNA-Seq raw FASTQ reads from Gene Expression Omnibus (GEO).

NKAP overexpression accessions: SRR18327220, SRR18327229, SRR18327230

CTRL overexpression accessions: SRR18327223, SRR18327224, SRR18327225

```bash
for i in 20 23 24 25 29 30 ; do prefetch SRR183272$i ; fasterq-dump SRR183272$i ; done
```

2. QC on FASTQ files
```bash
mkdir raw_qc
fastqc -t 12 *fastq
```