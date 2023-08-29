1. Download Single Cell RNA-Seq raw FASTQ reads from Gene Expression Omnibus (GEO).  

2. QC

3. Map & Sort

4. Index

5. a. Peak Calling  
```bash
makeTagDirectory ../new_peak_calling/tag_dir_nkap_kd_input/ SRR24139031_Aligned.sortedByCoord.out.bam
findPeaks tag_dir_nkap_kd -style histone -o nkap_kd.txt -i tag_dir_nkap_kd_input/
```
