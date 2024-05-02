### Preprocessing

* FastQC

To view the quality of the raw sequencing data FastQC was used. The quality of both Illumina reads (DNA and RNA) was checked.

Input: raw sequencing read files.

Output: html report files. 

Result for FastQC of Illumina RNA-reads. Here we can see that the quality of the reads is poor and trimming of the reads is necessary. 
![Skärmavbild 2024-04-23 kl  21 11 16](https://github.com/denrav99/GA_project_paper4/assets/143640779/e2657053-471d-40dd-a6ac-fae7f19472da)

Result for FastQC of Illumina DNA-reads (SRR6058604_scaffold_06.1P.fastq.gz). The quality of the DNA-reads seem to be satisfactory. 
![Skärmavbild 2024-04-23 kl  21 15 36](https://github.com/denrav99/GA_project_paper4/assets/143640779/0978dd8b-8d5f-425b-ab82-b95200bbcabf)

Result for FastQC of Illumina DNA-reads (SRR6058604_scaffold_06.2P.fastq.gz).
![Skärmavbild 2024-04-23 kl  21 17 44](https://github.com/denrav99/GA_project_paper4/assets/143640779/9f03060e-1919-4e7b-bfb2-aaf8bb0f95ca)

* Trimmomatic

FastQC of the Illumina RNA-reads show that the quality of the reads was less than satisfactory. Trimmomatic was therefore used to remove adapters and low quality reads. Trimmomatic was only performed on one untrimmed sample and the rest of the samples had trimmed data provided.

Input: Fastq file of untrimmed raw Illumina RNA-reads.

Output: Fastq file of Illumina RNA-reads trimmed of adapters, reads shorter than 36bp and reads with mean quality below 14 in a 4bp sliding window. 

After trimmomatic was performed, the quality of the trimmed RNA-reads was checked using FastQC once again. 

Result of FastQC on trimmed Illumina RNA-reads. Here we can see that the poor quality reads have been removed successfully. 
![Skärmavbild 2024-04-23 kl  21 17 44](https://github.com/denrav99/GA_project_paper4/assets/143640779/6e1ee1c0-d934-4088-a9fd-47c487a9e459)

### Genome assembly
* Flye

To assemble the PacBio DNA sequencing reads, the software Flye was used initially. 

Input: Fastq-files with raw PacBio DNA-reads.

Output: Fasta files of assembled genome. 

To assess the quality of the resulting assembly from Flye, Quast was used to create a quality report. The report showed that the total length of the assembled genome was 34.7Mb, this result is reasonable since in the assembly performed in the experiment by Bin Tean et al. scaffold 6 had a length of 26.6Mb. This combined with the fact that the number of contigs was not too high resulted in the decision to keep the assembly. 

Initial Quast report.

![Skärmavbild 2024-04-24 kl  19 19 53](https://github.com/denrav99/GA_project_paper4/assets/143640779/aa487744-7bb7-4130-8a77-f49928b56c34)

* BWA, Pilon and RepeatMasker

To further increase the quality of the assembly, Pilon was used to correct the assembly with the Illumina short DNA-reads. Prior to running Pilon the Illumina DNA-reads was aligned to the assembly using the aligner BWA. 

Input: Fasta file containing the assembled PacBio reads, as well as the Illumina DNA-reads.

Output: Default ouptput from BWA is a SAM file containing the mapped Illumina DNA-reads but this was converted to a BAM file by piping the output to samtools view.

To view how many of the Illumina DNA-reads had mapped to the assembled genome, Samtools flagstat was used and it showed that 97% of the reads was successfully mapped to the assembly. 

The resulting BAM-file was then sorted and indexed using Samtools sort and Samtools index. The resulting files were used as input along with the assembled genome to Pilon which resulted in a corrected assembly. Following the Pilon correction RepeatMasker was used to mask the repeated regions so that these are not included in downstream analysis. 

To see if the correction of the assembly made a difference in quality, Quast was performed once again. 

Quast report following Pilon correction and repeatmasker. 

![Skärmavbild 2024-04-24 kl  19 37 07](https://github.com/denrav99/GA_project_paper4/assets/143640779/8c725308-222b-4fe6-9d58-42f2450f1ce6)

### Structural and Functional annotation

* STAR RNAseq alignment

STAR was used to align the Illumina RNA-reads to the assembly. 

Input: Fasta file with masked assembly along with all 8 Illumina RNAseq Fastq files.

Output: Sorted and indexed bam.bai files containing the mapped, sorted and indexed RNA reads. 

Samtools flagstat was then used to see how many of the RNA reads got mapped to the assembly, this showed that 100% of the reads were mapped to the assembly.

* BRAKER

BRAKER is a combination of GeneMark-ET and AUGUSTUS that uses DNAseq and RNAseq data to generate a full structural annotation.

Input: Fasta file with masked assembly along with the bam files produced by STAR containing the mapped RNAseq reads. 

Output: gff file containing the structural annotation. This files contains the gene predictions, their start and stop positions, their structure as well as the coding sequences. The coding sequences were extracted from the gff file into a fasta file using gffread. 

* EggNOG-mapper

BRAKER only showed were the genes were predicted to be and their structure, to see the function of these genes eggNOG-mapper was used. It uses precomputed orthologous groups and phylogenies from the eggNOG database (http://eggnog5.embl.de/) to transfer functional information from fine-grained orthologs only. 

Input: The fastafile generated from gffread along with the gff file from BRAKER.

Output: The expected output was that the functional annotations should be included in a decorated gff file that contained both structural and functional annotations. However the decorated gff file that was created had no annotations at all and the functional annotations could be found in a separate annotations file. For this reason a I wrote a bash script that modified the original gff file so that all commented lines were ignored and the remaining lines, being only the lines of structural annotations, were copied into a new modified.gff file. This was then used as input for eggNOG to see if this would give me a decorated gff file containing both structural and functional annotations. However the results were not improved so I decided to use the results of the first functional annotations. 

#### Differential expression analysis

To see how many RNA-reads were mapped back to the genome and where they were mapped to, HtSeq was used. 




