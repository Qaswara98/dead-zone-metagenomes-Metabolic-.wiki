# Project Plan  
**Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”**

---

## 1 Overview  
We replicate and extend Thrash *et al.* 2017 to clarify the metabolic potential and in-situ activity of dominant **uncultivated** bacterioplankton during seasonal hypoxia in the northern Gulf of Mexico (nGOM).A representative, down-sampled subset of the original reads keeps compute and storage needs manageable.

---

## 2 Scientific Background  
Nutrient-driven eutrophication fuels expansive coastal hypoxia (“dead zones”). Although microbial respiration drives oxygen loss, many abundant taxa remain uncultured and poorly characterised.Thrash *et al.* combined shotgun **metagenomics** and **metatranscriptomics** to assemble dozens of high-quality MAGs and linked them to nitrogen, sulfur and carbon cycling.Re-analysing these data with modern tools will sharpen our understanding of lineage-specific functions.

---

## 3 Objectives  
1. **Co-assemble** metagenomic reads and recover high-quality MAGs.  
2. Assign robust **taxonomy** using the Genome Taxonomy Database (GTDB).  
3. Functionally annotate MAGs and **reconstruct KEGG pathways**.  
4. Map RNA-seq reads to MAGs, quantify gene expression, and identify lineage-specific roles in hypoxia-relevant processes.  
5. Estimate **relative DNA abundance** of each MAG across oxic–hypoxic gradients.

---

## 4 Datasets  

| Library | Accession | Environment |
|---------|-----------|-------------|
| DNA-1   | SRR4342129 | Hypoxic |
| DNA-2   | SRR4342133 | Oxic |
| RNA-1   | SRR4342137 | Hypoxic |
| RNA-2   | SRR4342139 | Oxic |

---

## 5 Software & Toolchain  

| Stage | Primary tool(s) | Version(s) / notes |
|-------|-----------------|--------------------|
| Raw-read QC | FastQC · MultiQC | 0.12.1 · 1.18 |
| Read trimming | Trimmomatic | 0.39 (RNA only) |
| Metagenome assembly | MEGAHIT | 1.2.9 (`--preset meta-large`) |
| Assembly QC | QUAST | 5.0.2 |
| Coverage profiling | `jgi_summarize_bam_contig_depths` | (MetaBAT suite) |
| Binning | MetaBAT2 | 2.12.1 |
| Bin quality | CheckM | 1.1.3 — keep ≥ 90 % / ≤ 5 % |
| Taxonomy | GTDB-Tk | 2.4.0 (GTDB R214) |
| Structural annotation | Prokka | 1.45 |
| Functional annotation | eggNOG-mapper | 2.1.9 |
| Pathway mapping | Pathview (R) | KEGG overlays |
| RNA mapping | BWA-MEM · SAMtools | 0.7.17 · 1.20 |
| Expression counts | featureCounts | 2.0.3 |
| Abundance calc. | Python / R | `coverage × contig_length ➜ %` |

---

## 6 Analysis Workflow  

### 6.1 Quality Control & Trimming  
* FastQC → MultiQC summary  
* Trimmomatic on RNA (DNA left untrimmed)  
* Re-run FastQC to confirm improvements  

### 6.2 Metagenome Co-assembly  
* MEGAHIT on combined DNA reads  
* Filter contigs < 1 kb  
* QUAST report (N50, L50, GC, largest contig)  

### 6.3 Coverage Profiling & Binning  
* Map DNA reads → contigs (BWA-MEM)  
* `jgi_summarize_bam_contig_depths` to create depth matrix  
* MetaBAT2 binning  
* CheckM; retain **high-quality MAGs**  

### 6.4 Taxonomy & Annotation  
* GTDB-Tk classification  
* Prokka structural annotation  
* eggNOG-mapper functional annotation  
* Pathview: KO lists → KEGG pathway diagrams  

### 6.5 RNA-seq Mapping & Expression  
* Concatenate HQ MAGs → reference FASTA  
* Index and map RNA reads (BWA-MEM)  
* Sort & index BAMs (SAMtools)  
* featureCounts using Prokka GFF → CDS counts  
* Normalise (TPM) and plot top-expressed genes  

### 6.6 MAG Abundance & Differential Patterns  
* Calculate % abundance (`coverage × length`)  
* Compare oxic vs hypoxic stations; integrate with expression data  

### 6.7 Reporting & Visualisation  
* Heatmaps (gene expression by MAG & station)  
* Barplots (MAG abundance vs dissolved O₂)  
* Pathview KEGG diagrams (N, S, C cycling)  

---

## 7 Deliverables  
* **High-quality MAG collection** (FASTA, CheckM report, GTDB taxonomy)  
* **Annotated gene catalogues** (KO / COG tables)  
* **KEGG pathway figures** per lineage  
* **Expression & abundance plots** (heatmaps, barplots)  
* **Written report** linking DNA potential to RNA activity  

---

## 8 Broader Impact  
Deciphering the metabolic repertoire and real-time activity of uncultivated nGOM bacterioplankton will refine coastal biogeochemical models and may guide nutrient-reduction strategies that shrink hypoxic zones worldwide.

---

## 9 Key Reference  
Thrash JC, Seitz KW, Baker BJ *et al.* (2017) *mBio* 8(5): e01017-17. https://doi.org/10.1128/mBio.01017-17
