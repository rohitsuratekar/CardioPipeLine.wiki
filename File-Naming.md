Use of `snakemake` provides flexibility in starting pipeline from any step and it will automatically generate required input files. However, this put constraints on how files will be named in this analysis. In case one want to use their own input, they MUST use input file name according to following rules.

Here `repository/` is the path to downloaded `CardioPipeLine` repository and `base/` is the base folder path defined in your `config.yaml` file.

| File Name | Path | Note |
| -- | -- | -- |
| config.yaml | repository/config | Main configuration file |
| samples.csv | repository/config | Samples information |
| SRR_ID.sra | base/sra | SRA file |
| SRR_ID.sra.fastq | base/fastq | Reads for Single Layout |
| SRR_ID.sra_1.fastq | base/fastq | Forward Reads for Paired Layout|
| SRR_ID.sra_2.fastq | base/fastq | Reverse Reads for Paired Layout|
| SRR_ID.sra.filtered.fastq | base/filtered | rRNA filtered reads for Single Layout|
| SRR_ID.sra.filtered_1.fastq | base/filtered | Forward rRNA filtered reads for Paired Layout|
| SRR_ID.sra.filtered_2.fastq | base/filtered | Reverse rRNA filtered reads for Paired Layout|
| SRR_ID.sra.Aligned.sortedByCoord.out.bam | base/bams | Aligned and sorted BAM file |
| SAindex + other files | base/index/star | Index files for STAR |
| *.stats, *.dat | base/index/sortmerna | Index files for SortMeRNA |
| pos.bin + other files | base/index/salmon | Index files for Salmon |
