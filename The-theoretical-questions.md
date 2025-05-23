# Reads quality control

1. What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?
- FASTQ records consist of four lines:  
  1. `@<identifier>`  
  2. Sequence (A/T/G/C/N…)  
  3. `+` (optionally repeated identifier)  
  4. Phred-encoded quality string (ASCII characters encode base-call confidence)  
- Paired reads are distinguished by `/1` and `/2` (or `_R1`/`_R2`) suffixes in their identifiers, allowing tools to match forward and reverse mates.

2. What is read preprocessing?
Any trimming or filtering performed on raw reads before analysis, such as removing adapters, trimming low-quality bases, filtering by minimum length, or discarding ambiguous/low-complexity reads.

3. What parameters are of interest when looking into read quality?
- **Per-base quality scores** (mean, distribution)  
- **Adapter contamination** (presence of known adapter k-mers)  
- **Per-sequence GC content** (compare to expected)  
- **Read length distribution** after trimming  
- **Duplication levels** (overrepresented sequences)

# Genome and Metagenome Assembly

4. What does it mean to assemble genomic reads and what should the output be?
Reconstruct longer contiguous sequences (“contigs”) by merging overlapping short reads.  
**Output:** a FASTA file of contigs

5. What information can you get from the plots and reports given by the assembler (if you get any)?

- **N50/L50** (contiguity metric)  
- **Total assembled bases**  
- **GC content**  
- **K-mer spectra** (error vs. true sequence)  
- **Assembly graph statistics** (node/edge counts, repeats)

6. What intermediate steps generate informative output about the assembly?
- **K-mer counting** (genome size estimate, repeat content)  
- **Error correction logs**  
- **Assembly graph summaries** (bubbles, tips, branches)

7. How many contigs do you expect? How many do you obtain?

8. What are “contigs”, “unitigs” and “scaffolds”?
- **Unitig:** unambiguous path in the assembly graph  
- **Contig:** sequence derived from unitigs (no gaps)  
- **Scaffold:** ordered/oriented contigs linked by mate pairs, may include Ns

9. Do you expect the same result between different assemblers, for the same data?
No—algorithms, k-mer choices, and error handling differ, yielding varying assemblies.

10. What does it mean that coverage of a genome is 98% at depth of 40X?
Each base is covered ∼40× on average, and 98 % of genome positions have ≥1 read.

11. Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean?
Yes—`N` indicates an unknown base; IUPAC codes (e.g. R, Y) represent ambiguity or heterozygosity.

# Assembly evaluation

12. What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three.
At least three of:  
- **N50** (contiguity)  
- **Total assembled length** (completeness)  
- **Error rate** (mismatches/indels per kbp)  
- **GC content deviation**  
- **Contig count** (assembly fragmentation)

# Binning

15. Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they?
- **Coverage:** per-contig read depth profile  
- **Tetranucleotide frequency:** 4-mer usage signature per contig

16. Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.  
a. Do the numbers add up?  
Binned contigs often total fewer than assembly contigs (some remain unbinned).  
b. Is this expected? What does it mean?
Expected: small or low-coverage contigs can be unbinned, reflecting complexity or rarity.

# Binning evaluation

17. How does CheckM estimate the completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?

- **Completeness:** fraction of expected single-copy markers found  
- **Contamination:** presence of multiple copies of those markers  
Estimates may deviate for novel lineages.

# Annotation

18. What is the difference between structural and functional annotation?
- **Structural:** gene model prediction (CDS, rRNA, tRNA, exons/introns)  
- **Functional:** assignment of putative roles (EC numbers, COG, KEGG, GO)

19. What types of features are detected by the software? Would you trust the prediction of some features over others and why?
- **rRNA/tRNA:** highly reliable (conserved structure)  
- **CDS:** moderate (start/stop ambiguity)  
- **Hypothetical proteins:** low (no homology)

20. Why is it more difficult to do the functional annotation in eukaryotic genomes?
Introns, alternative splicing, UTRs, and larger genomes require complex models and extensive training data.

# Phylogenetic placement

24. How precise are the taxonomic IDs you got?  
a. How could you improve them?  
Improve with manual curation or additional markers.  
b. What are the implications of erroneous IDs to the analyses?
Erroneous IDs can mislead ecological or functional interpretations.

# Mapping

25. What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM instead of SAM files?
- **SAM:** human-readable alignment format  
- **BAM:** compressed binary; smaller and indexable—preferred for downstream workflows