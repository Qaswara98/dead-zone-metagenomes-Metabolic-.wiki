# Project Plan: Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico "Dead Zone"

## Overview
This project replicates and extends key analyses from Thrash et al. (2017) (Paper 3), focusing on the metabolic roles of uncultivated bacterioplankton in the hypoxic "dead zone" of the northern Gulf of Mexico (nGOM). Due to computational limitations, all analyses will be performed on a curated subset of the original sequencing data.

## Scientific Background
Hypoxic zones are expanding globally due to nutrient-driven eutrophication. In the nGOM, these conditions lead to the formation of one of the world's largest seasonal "dead zones," severely impacting marine ecosystems. Despite extensive microbial activity during hypoxia, many of the dominant microbial lineages remain uncultivated, and their ecological functions are poorly understood.

Thrash et al. (2017) combined shotgun metagenomics and metatranscriptomics to explore the genomes and activity of these uncultivated lineages, identifying their roles in nitrogen, sulfur, and carbon cycling.

## Objectives
- Assemble and bin metagenomic sequences from hypoxic and oxic water samples
- Assign taxonomy to genome bins using phylogenetic and marker gene methods
- Functionally annotate bins and predict metabolic pathways
- Map metatranscriptomic data to assess gene expression and metabolic activity
- Explore lineage-specific contributions to key biogeochemical processes

## Dataset
A reduced dataset from the original study is used to ensure feasibility. Samples span a range of DO concentrations and were selected to capture diversity in microbial composition and function.

# Software and Tools

## Reads Quality Control & Preprocessing
- **FastQC** – assess initial read quality.
- **Trimmomatic** – remove adapters and low-quality bases.

## Metagenome Assembly
- **Megahit** – highly efficient assembler for complex metagenomes.  
- **SPAdes (optional)** – for hybrid assemblies (note high memory usage).

## Assembly Evaluation
- **QUAST** – for evaluating assembly metrics.
- **MUMmerplot** – visualize alignments and contigs.

## Binning
- **MetaBAT** – automates binning based on tetranucleotide frequencies and abundance profiles.
- **CheckM** – assess completeness, contamination, and basic taxonomic assignment.

## Functional Annotation
- **Prokka** – for quick structural and functional annotation of bacterial genomes.
- **EggNOGmapper** – for deeper functional annotation and orthology assignment.

## Taxonomic Classification
- **GTDB-Tk** – accurate taxonomic assignment of MAGs.

## RNA Mapping & Expression Analysis
- **BWA** – align DNA reads (non-spliced).
- **STAR** – spliced alignment of RNA-seq reads.
- **SAMtools** – convert and sort SAM to BAM.
- **HTSeq / featureCounts** – count RNA reads per gene.
- **DESeq2** – analyze gene expression.

## Visualization
- **IGV** – for interactive genome annotation and expression visualization.
- **ACT** – pairwise comparison between assemblies.

## Optional: Genome Scaffolding (Hi-C-based)
- **Yahs** – efficient scaffolder using Hi-C data (if chromatin structure reconstruction is desired).

##  Analysis Workflow

### Core Analyses

1. **Read Preprocessing**
   - Assess quality with `FastQC`
   - Trim adapters and low-quality bases using `Trimmomatic`
   - Re-check quality post-trimming with `FastQC`

2. **Metagenomic Assembly**
   - Assemble reads using `Megahit`
   - Evaluate assembly quality with `QUAST`
   - Optional: visualize alignments with `MUMmerplot`

3. **Binning of Assembled Contigs**
   - Perform binning with `MetaBAT`

4. **Phylogenetic Placement**
   - Assign taxonomy using `GTDB-Tk` and ribosomal protein phylogenies

5. **Functional Annotation**
   - Annotate genomes with `Prokka`
     - Prefer `HMM` over `DIAMOND` for functional hits

6. **RNA Expression Analysis**
   - Map reads with:
     - `STAR` (for RNA-seq, splice-aware)
     - `BWA` (for DNA mapping, splice-unaware)
   - Process alignments with `SAMtools`
   - Count reads using:
     - `HTSeq` (more readable, but slower)
     - `featureCounts` (faster, but stricter format)
   - Perform expression analysis with `DESeq2`
     - Note: statistical power may be limited in small datasets

---

###  Extra/Optional Analyses

- Estimate **abundance** of bins across samples
- Refine taxonomy using **GTDB-Tk** and manual curation
- Perform **pathway reconstruction** using KEGG and MetaCyc annotations
- Compare **gene expression across bins or gene families**
  - Focus on: respiratory genes, CAZymes, nitrogen/sulfur pathways
- Conduct **ortholog clustering** and **comparative genomics**
- Optional: use **Hi-C scaffolding** with `Yahs` for chromosome-scale assemblies
---

## Directory Structure
```
dead-zone-metagenomes/
├── data/
│   ├── raw_reads/            # Trimmed Paired DNA fastq.gz and untrimmed Paired RNA fastq.gz
│   └── trimmed_rna_v2/       # Trimmed Paired RNA fastq.gz
│
├── scripts/
│   ├── preprocessing/        # Trimming, FastQC, MultiQC
│   ├── qc/                   # Assembly QC (QUAST)
│   ├── assembly/             # Metagenome assembly (MEGAHIT)
│   ├── binning/              # Depth profiling, MetaBAT2, CheckM, extraction
│   ├── annotation/           # Prokka annotation
│   └── mapping/              # Concatenate/index bins, RNA mapping, featureCounts
│
└── results/
    ├── qc/                   # FastQC & MultiQC reports
    ├── quast_dna/            # QUAST assembly QC
    ├── assembly_dna/         # Assembled contigs
    ├── depth/                # Contig coverage tables
    ├── bins/                 # Raw MetaBAT2 draft genomes
    ├── checkm/               # CheckM storage, lineage & QA tables
    ├── bins_high_quality/    # Filtered MAG FASTAs
    ├── annotation/           # Prokka outputs + merged GFF
    └── mapping/              # Reference & RNA mapping + counts
├── docs/
│   └── project_plan.md
├── README.md
└── environment.yml
```

## Deliverables
- High-quality genome bins (MAGs)
- Annotated gene catalogs with taxonomic and functional profiles
- Expression heatmaps and metabolic reconstructions
- Summary figures and comparative plots
- Final written report and notebook outlining key findings

## Broader Impact
This project contributes to understanding microbial adaptation and ecosystem function in hypoxic marine zones. By characterizing the metabolic potential and activity of uncultivated microbes, we enhance our ability to model and potentially mitigate nutrient-driven hypoxia in coastal systems.

## References
Thrash JC, Seitz KW, Baker BJ, et al. (2017). Metabolic roles of uncultivated bacterioplankton lineages in the northern Gulf of Mexico "dead zone". *mBio*, 8(5), e01017-17. https://doi.org/10.1128/mBio.01017-17

