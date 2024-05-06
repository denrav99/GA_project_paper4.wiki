#### Reads quality control
* 1. What is the structure of a FASTQ file? How is the quality of the data stored in
the FASTQ files and how are paired reads identified?

Fastq files consists of 3 informative lines, these tells us the sequence identity, sequencing information, sequence (basecalls) along with the quality of the reads. The quality scores of the reads are given Phred +33 encoded. 

Paired reads are identified by having two fastq format files, one for each read in the pair. 

* 2. What is read preprocessing?

Reads preprocessing is when you view the quality of the reads in the fastq files using software like fastqc before continuing to downstream analysis. In this step we remove reads that have low quality along with the adapters that are attached for to the reads.  

3. What parameters are of interest when looking into read quality?
4. How is the quality of your data?
5. How important is read preprocessing for downstream analyses and why?
6. What can generate the “fails” in FastQC that you observe in your data? Can
these cause any problems during subsequent analyses?

#### Reads preprocessing
7. How many reads have been discarded after trimming?
8. How can this affect your future analyses and results?
9. How is the quality of your data after trimming?
10. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?

#### Genome and Metagenome Assembly
11. What does it mean to assemble genomic reads and what should the output
be?
12. What information can you get from the plots and reports given by the
assembler (if you get any)?
13. What intermediate steps generate informative output about the assembly?
14. How many contigs do you expect? How many do you obtain?
15. What are “contigs”, “unitigs” and “scaffolds”?
16. What are the k-mers? What are the problems and benefits of choosing a
small or a large k-mer?
17. Some assemblers can include a read-correction step before doing the
assembly. What is this step doing?
18. Do you expect the same result between different assemblers, for the same
data?
19. What does it mean that coverage of a genome is 98% at depth of 40X?
20. Would you expect to see other letters than A, T, G, C in the DNA sequence of
an assembly? If so, what would they mean?

#### Assembly evaluation
21. What are the measures that we can use to summarize the quality of an
assembly? Name and explain at least three.
22. How does your assembly compare with the reference assembly? What could
have caused the differences?
23. Why do you think your assembly is better/worse than the public one?

#### Annotation
29. What is the difference between structural and functional annotation?
30. What types of features are detected by the software? Would you trust the
prediction of some features over others and why?
31. How many features of each kind are detected in your contigs? Do you detect
the same number of features as the authors? How do they differ?
32. Why is it more difficult to do the functional annotation in eukaryotic genomes?
33. How many genes are annotated as ‘hypothetical protein’? Why is that so?
How would you tackle that problem?
34. How can you evaluate the quality of the obtained functional annotation?

#### Mapping
39. What are SAM files and what information can we find in them? How are BAM
files different from SAM files and why do we always want to have BAM
instead of SAM files?
40. What percentage of your reads map back to your contigs? Why do you think
that is?
41. What can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
42. Why can there be reads that don’t align to genes? How does that relate to the
type of sequencing data you are mapping?
43. What do you interpret from your read coverage differences across the
genome?
44. Do you see big differences between replicates?
(Optional for all papers, questions 45-48) Post-mapping analyses
45. What are VCF files and what information can we find in them? How are BCF
files different from VCF files?
46. Why is filtering important for variant calling? What parameters can we use to
filter out low quality variants and what are they?
47. How many SNPs and INDELs do you get?
a. What is the quality of those variants?
b. How are the variants distributed along the genome?
48. What is the difference between the variant quality, the mapping quality and
the fastq quality?

#### Read counting
49. In the metagenomics project, the data doesn’t offer enough statistical power
for a differential expression analysis. Why not? What can you still tell from the
data only from the read counts?
50. What is the distribution of the counts per gene (plot a histogram of read
counts per gene)? Are most genes expressed? How many counts would
indicate that a gene is expressed?

#### Expression analyses
51. If your expression results differ from those in the published article, why could
it be?
52. How do the different samples and replicates cluster together?
53. What effect and implications does the p-value selection have on the
expression results?
54. What is the q-value and how does it differ from the p-value? Which one
should you use to determine if the result is statistically significant?
55. How did you sort your differential expression results? Why?
56. Do you need a normalization step? What would you normalize against? Does
DESeq do it?
57. What would you do to increase the statistical power of your expression
analysis?