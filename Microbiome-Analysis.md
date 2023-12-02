1. Download FASTQ files [PRJNA932045](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA932045), [PMC10355691](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10355691/)  
```bash
mkdir raw_fastq
cd raw_fastq
for i in SRR23354{681..730} ; do prefetch $i ; fasterq-dump $i -e 20 & done
```

2. QC on raw sequencing files to check for quality
```bash
mkdir raw_qc
fastqc -t 24 *fastq -o raw_qc
```

3. Generate manifest.tsv 
```bash
echo -e "sample-id\tforward-absolute-filepath\treverse-absolute-filepath" > manifest.tsv
for i in *_1.fastq ; do echo -e "${i%_1.fastq}\t`readlink -f ${i}`\t`readlink -f ${i%_1.fastq}_2.fastq`" >> manifest.tsv; done
```

4. Import as QIIME artifact, create visualization file
```bash
qiime tools import --type 'SampleData[PairedEndSequencesWithQuality]' --input-path manifest.tsv --output-path artifact.qza --input-format PairedEndFastqManifestPhred33V2
qiime demux summarize --i-data artifact.qza --o-visualization artifact.qzv
```

4. Denoise and merge paired end reads with DADA2
```bash
qiime dada2 denoise-paired --i-demultiplexed-seqs artifact.qza --p-trunc-len-f 244  --p-trunc-len-r 200 --p-trim-left-f 4 --p-trim-left-r 12 --p-n-threads 0 --o-table table.qza --o-representative-sequences rep-seqs.qza --o-denoising-stats denoising-stats.qza
