# The "Microbial Dark Matter"

# Introduction

---
# Methods and Materials

This section briefly outlines the computational environment, data sources, and bioinformatic workflows used in our study. All analyses were conducted on UPPMAX’s “snowy” cluster and managed with SLURM job submissions.
## Dataset

Metagenomic and metatranscriptomic data were obtained from two sampling sites (D1 and D3) in the Northern Gulf “dead zone.” DNA sequence data comprise 2 × 150 bp paired-end reads for SRR4342129 and SRR4342133, and RNA data comprise untrimmed 2 × 150 bp paired-end reads for SRR4342137 and SRR4342139. All reads are available via NCBI SRA under the corresponding BioSample accessions. To facilitate rapid prototyping, analyses were initially limited to this representative subset.


## Quality Control

Raw DNA and RNA FASTQ files were evaluated with FastQC, and the resulting reports were aggregated using MultiQC to determine whether adapter removal or trimming was necessary.

## Preprocessing

DNA reads had been adapter- and quality-trimmed prior to download and required no further processing. RNA reads were trimmed in paired-end mode using Trimmomatic v0.39 with the TruSeq3-PE adapter file.

## Post-Preprocessing Quality Control

After adapter removal and quality trimming, RNA-seq reads were assessed with FastQC and the reports aggregated in MultiQC to determine whether any further preprocessing was necessary.

## Assembly

DNA reads were co-assembled with MEGAHIT v1.2.9 using parameters optimised for low-abundance sequences (`--min-count 3`, k-mer sizes 21–87 in steps of 12, `--kmin-1pass --mem-flag 3`). The resulting contigs were retained for downstream binning and annotation.

## QC of assemblies

Following metagenomic co-assembly, the final contigs file was verified for existence and quality assessed using QUAST v5.0.2. The analysis was run in large-genome mode (`--large`) with k-mer statistics enabled (`--k-mer-stats`). QUAST generated comprehensive metrics including N50, total assembly length, GC content, and k-mer distributions to guide downstream binning and functional annotation.

##  Read Mapping to Assembled Contigs
Prior to coverage profiling and binning, paired-end DNA reads from SRR4342129 and SRR4342133 were aligned back to the co-assembled contigs (`final.contigs.fa`) using BWA‐MEM (v0.7.18) and Samtools (v1.20). First, the contig FASTA was indexed with `bwa index`. Each sample’s forward and reverse trimmed reads were then mapped with `bwa mem -t 16`, piped directly into `samtools view -b` for BAM conversion and `samtools sort -` to produce coordinate-sorted BAM files. Sorted BAMs were indexed (`samtools index`) and summarised with `samtools flagstat` to record alignment statistics.

## Coverage Profiling

Coverage profiling was performed on the coordinate-sorted BAM files produced in the previous mapping step using the `jgi_summarize_bam_contig_depths` utility from MetaBAT v2.12.1. Each BAM and its corresponding index were verified for presence before analysis. The `jgi_summarize_bam_contig_depths` command was then executed on the BAMs for SRR4342129 and SRR4342133 to generate a tab-delimited per-contig depth table (`depth.txt`), which serves as the coverage input for downstream binning into metagenome-assembled genomes.

## Binning into Metagenome-Assembled Genomes

Contigs from the co-assembly (`final.contigs.fa`) and the per-contig depth matrix (`depth.txt`) were used as input for MetaBAT2 (v2.12.1) to recover MAGs. MetaBAT2 was executed with eight threads (`-t 8`), specifying the contigs with `-i` and the depth matrix with `-a`. This step yielded a set of draft genome bins for subsequent quality assessment and annotation.


---
# Results

---
# Discussion

