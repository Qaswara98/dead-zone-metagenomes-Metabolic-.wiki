# The "Microbial Dark Matter"

# Introduction

# Methods and Materials

This section briefly outlines the computational environment, data sources, and bioinformatic workflows used in our study. All analyses were conducted on UPPMAX’s “snowy” cluster and managed with SLURM job submissions.
## Dataset

Metagenomic and metatranscriptomic data were obtained from two sampling sites (D1 and D3) in the Northern Gulf “dead zone.” DNA sequence data comprise 2 × 150 bp paired-end reads for SRR4342129 and SRR4342133, and RNA data comprise untrimmed 2 × 150 bp paired-end reads for SRR4342137 and SRR4342139. All reads are available via NCBI SRA under the corresponding BioSample accessions. To facilitate rapid prototyping, analyses were initially limited to this representative subset.

---

## Quality Control

Raw DNA and RNA FASTQ files were evaluated with FastQC, and the resulting reports were aggregated using MultiQC to determine whether adapter removal or additional trimming were necessary.

---

## Preprocessing

DNA reads had been adapter- and quality-trimmed prior to download and required no further processing. RNA reads were trimmed in paired-end mode using Trimmomatic v0.39 with the TruSeq3-PE adapter file.

## Assembly

DNA reads from SRR4342129 and SRR4342133 were co-assembled with MEGAHIT v1.2.9 using parameters optimised for low-abundance sequences (`--min-count 3`, k-mer sizes 21–87 in steps of 12, `--kmin-1pass --mem-flag 3`) and eight CPU threads. The resulting contigs were retained for downstream binning and annotation:



# Results


# Discussion

