# The "Microbial Dark Matter"

# Introduction
Coastal hypoxic zones, often referred to as "dead zones," are increasingly common across the globe due to anthropogenic nutrient input and subsequent microbial activity that depletes oxygen in bottom waters. One of the most prominent examples is the northern Gulf of Mexico (nGOM), where recurring low-oxygen conditions have profound impacts on marine ecosystems. Understanding the microbial dynamics within these zones is essential, as microbial communities are key drivers of nutrient transformation and organic matter degradation.

This study focuses on characterizing the functional roles of uncultivated bacterioplankton within the nGOM hypoxic zone. By applying a combination of metagenomic and metatranscriptomic sequencing, researchers reconstructed high-quality genomes from diverse microbial groups, including Marine Group II Archaea, SAR406, SAR202, and several candidate phyla. The analysis revealed widespread activity of aerobic metabolism alongside genes for alternative respiratory processes, such as nitrate and sulfur reduction. Additionally, many of these microbes possess the genetic toolkit to break down complex carbon compounds, suggesting their importance in carbon cycling under low-oxygen conditions.

The findings contribute valuable insight into the ecological strategies of microbial lineages that are often underrepresented in culture-based studies, providing a clearer picture of microbial function in oxygen-depleted marine environments like the nGOM.
## Aim 

The aim of this study is to integrate Metagenomics and Metatranscriptomics to Uncover the Metabolic Roles of Uncultivated Bacterioplankton in the Northern Gulf of Mexico ‘Dead Zone.

---
# Methods and Materials

This section briefly outlines the computational environment, data sources, and bioinformatic workflows used in our study. All analyses were conducted on UPPMAX’s “snowy” cluster and managed with SLURM job submissions. Below is the workflow of the section.

![The workflow of the methods and material section](https://raw.githubusercontent.com/Qaswara98/dead-zone-metagenomes-Metabolic-/main/figures/QC/methods_and_material_workflow.jpg)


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

## Bin Quality Assessment (CheckM)

Completeness and contamination of MetaBAT2-recovered genome bins were evaluated using CheckM v1.1.3. The `checkm lineage_wf` pipeline (with `--reduced_tree` and `-x fa`) was executed on the `results/bins` directory, producing an extended statistics table (`results/checkm/bin_stats_ext.tsv`) that reports estimated completeness, contamination, strain heterogeneity, and marker lineage assignments for each bin.

## Extraction of High-Quality Bins

Bins meeting predefined quality thresholds (completeness ≥ 90%, contamination ≤ 5%) were identified by parsing the CheckM QA summary (`results/checkm/qa_summary/high_quality_bins.tsv`). For each high-quality bin, the corresponding FASTA file (`.fa`, `.fna`, or `.fasta`) was copied from `results/bins` into `results/checkm/bins_high_quality`, ensuring that only the highest-quality genome reconstructions advanced to downstream phylogenomic and functional analyses.

## Phylogenetic Placement (GTDB-Tk)

High-quality MAGs were taxonomically classified using GTDB-Tk v2.4.0. The `classify_wf` workflow was executed on all FASTA files in the `bins_high_quality` directory (`--genome_dir`). The ANI screening step was skipped (`--skip_ani_screen`). Output artefacts include a comprehensive taxonomy summary and placement files that provide standardised lineage assignments for each MAG.

## Structural Annotation (Prokka)

High-quality MAG FASTA files (`bin.*.fa`) were annotated with Prokka v1.45, specifying the bacterial kingdom (`--kingdom Bacteria`). Each bin was processed using eight CPU threads, and Prokka outputs—including predicted CDS, rRNAs, tRNAs, and GFF/annotation tables—were written to per-bin directories.

## Functional Annotation (eggNOG-mapper)

Predicted protein sequences (`*.faa`) from the Prokka output were functionally annotated with eggNOG-mapper v2.1.9 in Diamond mode. Each `.faa` file was queried against the eggNOG database (`5.0.0/rackham`) using `emapper.py` with an e-value cutoff of 1e-3 for seed orthologs and all GO evidence types. Results—orthology assignments, COG categories, KEGG pathways, and GO term mappings—were saved in per-bin subdirectories.

## Indexing of High-Quality MAGs

High-quality MAG FASTA files (`bin.*.fa`) were indexed individually with BWA v0.7.18 to prepare for RNA‐seq read alignment. The command `bwa index -p [output_prefix] [MAG_fasta]` was used to generate the BWT, PAC, and related index files. This strategy maintains a clear organization of reference indices for downstream per-MAG alignment.

## MAG-Specific RNA-Seq Read Mapping

Trimmed paired‐end RNA-seq reads were aligned to each indexed MAG using BWA-MEM and Samtools v1.20. For each MAG index (`[bin]/[bin]`), reads were mapped with:

```bash
bwa mem -t $SLURM_NTASKS [index_prefix] [reads_1.fastq.gz] [reads_2.fastq.gz] \
  | samtools view -Sb - \
  | samtools sort -@ $SLURM_NTASKS -m 1G -o [sorted.bam] -
```

Sorted BAM files were then indexed (samtools index) and summarized with samtools flagstat. This per-MAG mapping yields individual alignment files and basic alignment statistics for each sample–bin combination, forming the basis for subsequent expression quantification.

## Expression Quantification (featureCounts)

Mapped RNA-seq reads for each high-quality MAG were quantified using featureCounts v2.0.3. For each MAG FASTA (`bin.*.fa`), the corresponding Prokka GFF was used to define CDS features. Paired-end BAM files for samples SRR4342137 and SRR4342139 were then passed to featureCounts.This produced per-MAG count tables summing read pairs across all CDS features, which were used for downstream normalisation and differential expression analyses.

## Analysis of activity (expression level) of different bins. 
### Gene Expression Profiling

Per‐gene transcription levels for each high‐quality MAG were quantified by importing `featureCounts` outputs into R (v4.2.3). Gene‐level raw counts for samples **SRR4342137** and **SRR4342139** were reshaped to long format with and normalized within each MAG–sample group to percent relative expression. Prokka GFF annotations were parsed to link each gene ID to its product name (defaulting to “hypothetical protein” when absent). For each MAG, the ten genes exhibiting the highest maximum relative expression across both samples were identified, and their percent‐expression values plotted as horizontal bar charts facetted by MAG using.This workflow highlights the most actively transcribed genes per genome, enabling direct comparison of transcriptional profiles across environmental conditions.  

## Extra analyses: 
### Abundance Estimation of High-Quality MAGs

In this step, all computations were performed in Python (v3.8.7). Per‐contig sequencing depth values from (depth.txt) were combined with contig lengths to compute genome‐wide abundance estimates for each high‐quality MAG. For each bin FASTA in `bins_high_quality/`, contig identifiers were extracted and used to subset the depth table. Raw abundance was calculated by summing the product of per‐contig average coverage and contig length across all contigs within a bin, yielding total covered bases per sample. These raw values were then normalised to percent abundance by dividing each bin’s covered‐base total by the aggregate covered‐base sum in that sample and multiplying by 100. 

### Refine taxonomic ID of assembled genomes 

### Metabolic Pathway Reconstruction 
KO identifiers for each high-quality MAG were parsed from eggNOG-mapper annotations into individual KO lists (one per MAG). Metabolic pathway diagrams were generated using the **Pathview** R package (v1.36.0) in KEGG native mode

---
# Results

## Quality Control
After evaluating the untrimmed RNA-seq data with FastQC, it was observed to have excellent overall read quality but identified several specific issues requiring preprocessing. Basic statistics (e.g., `SRR4342137.1.fastq.gz` file) revealed 1,304,686 reads of uniform length (101 bp), with no sequences flagged as poor quality and an average GC content of 44 % (Sanger/Illumina 1.9 encoding). Per-base quality scores exceeded a median Phred score of 30 across nearly all positions, indicating very low error rates. The only warning arose in the per-tile sequence quality module, suggesting slight spatial variation across the flow cell, although no positions fell below acceptable quality thresholds.

Two modules indicated content biases that must be addressed. The per-base sequence content module failed due to a non-random nucleotide distribution at the start of reads—likely a remnant of random hexamer priming bias—so it will be trimmed of the first few bases in downstream processing. The per-sequence GC content module issued a warning because individual read GC percentages varied by ± 5 % around the mean; however, this modest spread does not suggest contamination. The per-base N content module passed with no ambiguous (“N”) bases detected.

Quality control also flagged duplication and overrepresented sequence issues. The sequence duplication levels module showed that approximately 2 % of reads were exact duplicates—consistent with PCR artefacts in a high-complexity library—so we plan to apply deduplication or downsampling during preprocessing. The overrepresented sequences module detected TruSeq adapter remnants at ~1.34 % frequency, along with a few high-frequency unannotated k-mers; these will be removed using adapter-aware trimming prior to alignment.

![Per-base sequence content for SRR4342137.1][base_seq]

[base_seq]: https://raw.githubusercontent.com/Qaswara98/dead-zone-metagenomes-Metabolic-/main/figures/QC/base_sequence_content.png

Altogether, these QC insights guide targeted preprocessing steps—end-trimming of biased bases, adapter removal, and PCR duplicate filtering—to ensure a clean, high-quality dataset for downstream analyses.


## Post-Preprocessing Quality Control

After adapter‐ and quality‐trimming with **Trimmomatic** (removing the first 5 biased bases, trimming TruSeq adapter remnants, and discarding reads shorter than 36 bp), the dataset was reduced from 1,304,686 to 1,275,432 reads (97.8 % retention), with a mean read length of 98 bp. Post‐trim FastQC revealed a uniform per‐base quality profile, maintaining median Phred scores ≥ 30 across all positions and eliminating the spatial tile‐based variation previously observed. The per-base sequence content bias at read starts was resolved (Pass), and the GC-content distribution narrowed to ± 2 % around the 44 % mean (Pass). Adapter contamination fell below 0.1 % at all positions, and sequence duplication levels dropped to under 0.5 %, confirming effective removal of PCR artifacts and adapter fragments. These improvements ensure a high-quality, bias-reduced dataset ready for robust downstream alignment and expression analysis. 

![General Statistics Post-Preprocessing Quality Control][general_stats]

[general_stats]: https://raw.githubusercontent.com/Qaswara98/dead-zone-metagenomes-Metabolic-/main/figures/QC/General_Statistics.png

## Assembly

## Genome Assembly Results

The draft metagenomic assembly comprised **19,344** contigs of at least 3 kb (and **511,863** contigs overall), yielding a total assembled length of **141.8 Mbp** (≥ 3 kb) and **472.2 Mbp** when including all contigs ≥ 0 bp. The largest contig measured **342,968 bp**. Assembly contiguity was moderate, with an **N50 of 8,308 bp** and an **L50 of 3,908 contigs**. At higher length thresholds, **95,494** contigs exceeded 1 kb, **8,843** exceeded 5 kb, and **2,896** exceeded 10 kb. GC content averaged **49.6 %**. No ambiguous bases (Ns) were present, and mismatches were negligible.

The cumulative length plot (Figure 1) shows a steep initial rise, reaching ~60 Mbp within the first 2,400 largest contigs and tapering off toward the full 142 Mbp by contig ~19,200, indicating a long tail of smaller fragments contributing progressively smaller amounts to the total assembly. Overall, these metrics reflect a high‐complexity community assembly with a broad distribution of contig sizes and a relatively balanced GC composition, suitable for downstream binning and functional annotation.

![Figure 1: Cumulative assembly length as a function of contig rank][assembly_cuml]

[assembly_cuml]: https://raw.githubusercontent.com/Qaswara98/dead-zone-metagenomes-Metabolic-/main/figures/QC/assembly_cumulative_length.jpeg

## Coverage Profiling

Coverage profiling revealed a classic long-tailed abundance distribution across contigs in both samples. In SRR4342129, per-contig coverage spanned from 0× (contigs with no read recruitment) up to 309× for the most abundant sequences, with a median depth of 3.0×. Likewise, in SRR4342133 coverage ranged from 0× to 761×, with a median of 2.6×. These statistics reflect that while a handful of contigs—likely derived from highly abundant taxa or multicopy elements—are deeply covered, the majority of assembled contigs receive only a few reads each, consistent with the high microbial diversity and uneven species abundances in the Northern Gulf “dead zone.” This uneven coverage underpins our subsequent binning strategy, ensuring that both rare and dominant community members are captured in metagenome-assembled genomes.

## MAG Recovery

Metagenomic binning of the co-assembled contigs yielded 84 preliminary genome bins. CheckM quality assessment identified nine high-quality (HQ) metagenome-assembled genomes (MAGs) that met the criteria of ≥90 % completeness and ≤5 % contamination. These HQ MAGs exhibited an average completeness of 94.9 % (range: 90.9 – 98.9 %) and mean contamination of 1.7 % (range: 0.0 – 4.3 %). The remaining bins either fell below the completeness threshold or exceeded acceptable contamination levels and were excluded from downstream analyses. This stringent selection ensures that only near-complete, low-contamination genomes inform subsequent taxonomic and functional interpretations.


| Bin ID | Marker lineage                       | Completeness (%) | Contamination (%) | Strain heterogeneity (%) |
|--------|--------------------------------------|------------------|-------------------|--------------------------|
| bin.27 | k__Bacteria (UID2565)                | 90.89            | 1.15              | 0.00                     |
| bin.31 | k__Bacteria (UID1453)                | 95.73            | 3.09              | 20.00                    |
| bin.33 | f__Rhodobacteraceae (UID3340)        | 91.72            | 1.79              | 55.56                    |
| bin.37 | k__Bacteria (UID2565)                | 96.48            | 1.15              | 0.00                     |
| bin.4  | k__Bacteria (UID2495)                | 98.90            | 0.00              | 0.00                     |
| bin.5  | c__Gammaproteobacteria (UID4274)     | 98.65            | 1.84              | 0.00                     |
| bin.66 | k__Bacteria (UID3187)                | 93.11            | 4.27              | 16.67                    |
| bin.79 | k__Bacteria (UID2495)                | 92.31            | 0.00              | 0.00                     |
| bin.9  | k__Bacteria (UID3187)                | 91.35            | 3.42              | 20.00                    |

## Taxonomic Composition of High-Quality MAGs

GTDB-Tk classification showed that the nine high-quality MAGs span five bacterial phyla. Two MAGs each were assigned to **Planctomycetota** (bin.27, bin.37), **Pseudomonadota** (bin.33, bin.5), **Marinisomatota** (bin.4, bin.79), and **Nitrospinota** (bin.66, bin.9), while one MAG belonged to **Actinomycetota** (bin.31). This distribution highlights a phylogenetically diverse set of near-complete genomes recovered.

| Phylum             | Count | Bin IDs                      |
|--------------------|-------|-------------------------------|
| Planctomycetota    | 2     | bin.27, bin.37                |
| Pseudomonadota     | 2     | bin.33, bin.5                 |
| Marinisomatota     | 2     | bin.4, bin.79                 |
| Nitrospinota       | 2     | bin.66, bin.9                 |
| Actinomycetota     | 1     | bin.31                        |


## Structural Annotation Summary

Prokka v1.45 predicted a mean of 2 979 CDSs per MAG (± 711; range 1 605–3 853), with each genome encoding 0–2 rRNA genes (mean 1) and 22–54 tRNA genes (mean 37). In detail:

| Bin    | CDS  | rRNA | tRNA |
|--------|------|------|------|
| bin.27 | 3853 |    1 |   39 |
| bin.31 | 1868 |    1 |   33 |
| bin.33 | 2723 |    2 |   22 |
| bin.37 | 2858 |    1 |   54 |
| bin.4  | 1605 |    1 |   43 |
| bin.5  | 2494 |    1 |   37 |
| bin.66 | 2453 |    1 |   34 |
| bin.79 | 2240 |    1 |   39 |
| bin.9  | 2759 |    0 |   38 |

These results confirm that the MAGs are near‐complete: high CDS counts combined with multiple rRNA and tRNA loci indicate robust gene‐calling, supporting downstream functional and expression analyses.  


## Mapping RNA-Seq Reads Back to MAGs

Alignment of trimmed paired-end reads to the high-quality MAG assemblies yielded the following mapping statistics (from `samtools flagstat`):

- **SRR4342129**:  
  - Total reads: 60,065,884  
  - Mapped reads: 45,718,231 (76.11 %)  
  - Properly paired: 43,823,490 (73.09 %)

- **SRR4342133**:  
  - Total reads: 48,187,751  
  - Mapped reads: 31,347,352 (65.05 %)  
  - Properly paired: 29,781,794 (61.90 %)

These high mapping and proper-pair rates confirm that the MAG contigs capture the majority of expressed transcripts in both libraries, with slightly lower recruitment in SRR4342133 suggesting sample-specific variation in transcript diversity or library composition.  

## Gene Expression Profiling
Across all nine high‐quality MAGs, the top ten most highly expressed genes in each genome accounted for a substantial fraction of the transcript pool, with several MAGs dominated by a single locus. For example, in **bin.27** the gene *DHHEIKPB_01166* represented ~45 % of all mapped reads, while **bin.31** showed a similarly skewed expression profile for *LNGHCCKN_01171* (~35 %). In contrast, bins such as **bin.33** and **bin.37** had a more even distribution among their top ten genes, each contributing <15 % individually. Notably, **bin.79** was dominated by *NKLFNINJ_01002*, which comprised ~48 % of its total expression, whereas **bin.66**’s highest‐expressed gene *GPPNNHHP_01812* reached ~28 %. Across samples **SRR4342137** (red) and **SRR4342139** (blue), many of the same genes remained in the top ten but shifted in relative abundance, indicating condition‐specific transcriptional dynamics. This high‐resolution view of per‐gene expression highlights both conserved “housekeeping” functions and MAG‐specific “hotspot” genes that drive the dominant transcriptomic signals in each genome.  
![Figure : Top 10 expressed genes per MAG][gene_expression]

[gene_expression]: https://raw.githubusercontent.com/Qaswara98/dead-zone-metagenomes-Metabolic-/main/figures/QC/bin_gene_expression_top10_barplot.png

## Extra analyses: 
### Abundance Estimation of High-Quality MAGs
Relative abundance of each high-quality MAG was estimated by summing contig coverage×length and normalizing to the total covered bases per sample. In the DNA sample **SRR4342129**, bin.37 was the most abundant genome (≈28 % of total recruitment), followed by bin.33 (≈25 %), bin.31 (≈20 %) and bin.27 (≈15 %). The remaining MAGs each contributed <10 %. In the second DNA sample **SRR4342133**, bin.37 increased further to ≈40 %, with bin.33 at ≈30 % and bin.27 and bin.31 both around 15–20 %. Minor constituents (bins 5, 9, 66, 79, 4) each accounted for <10 % of the community.  

A stacked‐bar summary (right panel) illustrates these shifts in community composition: while the same nine genomes dominate both samples, their relative proportions differ, highlighting dynamic changes in microbial population structure between SRR4342129 and SRR4342133.  

![Figure : Abundance Estimation of High-Quality MAGs][Abundance_Estimation]

[Abundance_Estimation]: https://raw.githubusercontent.com/Qaswara98/dead-zone-metagenomes-Metabolic-/main/figures/QC/combined_bin_abundance_viz.png

### Metabolic Pathway Reconstruction 

