# Project Plan: Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico "Dead Zone"

## Overview
This project replicates and extends key analyses from Thrash et al. (2017), focusing on the metabolic roles of uncultivated bacterioplankton in the hypoxic "dead zone" of the northern Gulf of Mexico (nGOM). Due to computational limitations, all analyses will be performed on a curated subset of the original sequencing data.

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

## Analysis Workflow

### Core Analyses
1. **Read Preprocessing**
   - Quality assessment with FastQC
   - Adapter trimming (..)
   - Quality filtering (..)
   - Post-trimming QC

2. **Metagenomic Assembly**
   - Assemble reads into contigs using (..)
   - Evaluate assembly metrics (contig length, N50, total assembly size)

3. **Binning of Assembled Contigs**
   - Generate bins using tetranucleotide frequencies and coverage profiles
   - Visualize and refine bins with ESOM

4. **Bin Quality Assessment**
   - Estimate completeness and contamination using CheckM
   - Manually curate bins exceeding quality thresholds

5. **Phylogenetic Placement**
   - Assign taxonomy using ribosomal protein concatenated trees
   - Confirm with 16S rRNA gene sequences and CheckM marker gene analysis

6. **Functional Annotation**
   - Predict ORFs (Prodigal)
   - Annotate with KEGG, COG, MetaCyc, and CAZy databases
   - Identify genes involved in respiration, nitrogen and sulfur metabolism, and carbon processing

7. **RNA Expression Analysis**
   - Map RNA reads to genome bins (e.g., using BWA or Bowtie2)
   - Quantify expression (RPKM/TPM)
   - Analyze expression of key metabolic genes

### Extra/Optional Analyses
- Refine taxonomy using GTDB-Tk
- Compare bin abundances across oxygen gradients
- Reconstruct full metabolic pathways (KEGG modules)
- Conduct expression analysis for specific gene groups (e.g., oxidases, CAZymes)
- Perform comparative genomics and ortholog clustering

- Abundance of different organisms/bins. 
- Refine taxonomic ID of assembled genomes. 
- Metabolic pathway reconstructions for chosen bins 
- Analysis of expression data of chosen gene groups (i.e: respiratory genes, genes involved in carbohydrate metabolism, etc). 
- Comparisons across bins (pathways, expression of certain genes groups, etc). 
- Comparative genomics of bins 
- Ortholog gene clustering of bins
## Directory Structure
```
dead-zone-metagenomes/
├── data/
│   ├── raw_reads/
│   ├── trimmed_reads/
│   ├── assemblies/
│   ├── bins/
│   └── metadata/
├── results/
│   ├── QC_reports/
│   ├── annotation/
│   ├── expression/
│   ├── phylogenetics/
│   └── figures/
├── scripts/
│   ├── preprocessing/
│   ├── assembly/
│   ├── binning/
│   ├── annotation/
│   └── expression_analysis/
├── notebooks/
│   └── 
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

