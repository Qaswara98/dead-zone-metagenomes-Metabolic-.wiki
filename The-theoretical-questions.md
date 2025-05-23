# Reads quality control

1. What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?

2. What is read preprocessing?

3. What parameters are of interest when looking into read quality?

# Genome and Metagenome Assembly

4. What does it mean to assemble genomic reads and what should the output be?

5. What information can you get from the plots and reports given by the assembler (if you get any)?

6. What intermediate steps generate informative output about the assembly?

7. How many contigs do you expect? How many do you obtain?

8. What are “contigs”, “unitigs” and “scaffolds”?

9. Do you expect the same result between different assemblers, for the same data?

10. What does it mean that coverage of a genome is 98% at depth of 40X?

11. Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean?

# Assembly evaluation

12. What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three.

# Binning

15. Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they?

16. Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.  
a. Do the numbers add up?  
b. Is this expected? What does it mean?

# Binning evaluation

17. How does CheckM estimate the completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?

# Annotation

18. What is the difference between structural and functional annotation?

19. What types of features are detected by the software? Would you trust the prediction of some features over others and why?

20. Why is it more difficult to do the functional annotation in eukaryotic genomes?

# Phylogenetic placement

24. How precise are the taxonomic IDs you got?  
a. How could you improve them?  
b. What are the implications of erroneous IDs to the analyses?

# Mapping

25. What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM instead of SAM files?

26. What percentage of your reads map back to your contigs? Why do you think that is?

27. What do you interpret from your read coverage differences across the genome?

# Read counting

29. In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?

30. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?

# Expression analyses

31. If your expression results differ from those in the published article, why could it be?

32. How do the different samples and replicates cluster together?

33. How did you sort your differential expression results? Why?

34. Do you need a normalization step? What would you normalize against? Does DESeq do it?
