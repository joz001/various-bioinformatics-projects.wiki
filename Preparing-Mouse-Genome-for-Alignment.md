1. Download mouse genome and splice junctions
```bash
wget https://hgdownload.soe.ucsc.edu/goldenPath/mm39/bigZips/mm39.fa.gz
gunzip mm39.fa.gz
wget https://hgdownload.soe.ucsc.edu/goldenPath/mm39/bigZips/genes/mm39.ncbiRefSeq.gtf.gz
gunzip mm39.ncbiRefSeq.gtf.gz

```

2. Run STAR genomeGenerate
```bash
STAR --runThreadN 12 --runMode genomeGenerate --genomeDir . --genomeFastaFiles ../mm39.fa --sjdbGTFfile ../mm39.ncbiRefSeq.gtf
```