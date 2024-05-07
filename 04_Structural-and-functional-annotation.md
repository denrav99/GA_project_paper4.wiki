* STAR RNAseq alignment

STAR was used to align the Illumina RNA-reads to the assembly. 

Input: Fasta file with masked assembly along with all 8 Illumina RNAseq Fastq files.

Output: Sorted and indexed bam.bai files containing the mapped, sorted and indexed RNA reads. 

Samtools flagstat was then used to see how many of the RNA reads got mapped to the assembly, this showed that 100% of the reads were mapped to the assembly using the following command:

    samtools flagstat -@ 2 /proj/uppmax2024-2-7/nobackup/work/denise_paper4_bam_files/star_mapping/SRR6040092_Aligned.sortedByCoord.out.bam > /domus/h1/dera0219/project_paper4/03_func_struc_annotation/star_mapping/flagstat_quality_check_post_star_result.txt

* BRAKER

BRAKER is a combination of GeneMark-ET and AUGUSTUS that uses DNAseq and RNAseq data to generate a full structural annotation.

Input: Fasta file with masked assembly along with the bam files produced by STAR containing the mapped RNAseq reads. 

Output: gff file containing the structural annotation. This files contains the gene predictions, their start and stop positions, their structure as well as the coding sequences. The coding sequences were extracted from the gff file into a fasta file using gffread and the following commands:

    # Load modules
    module load bioinfo-tools
    module load bwa
    module load gffread

    # Your commands
    gffread /home/dera0219/project_paper4/03_func_struc_annotation/BRAKER/augustus.hints.gff3 \
    -g /home/dera0219/project_paper4/02_genome_assembly/assembly_correction/pilon/pilon.fasta.masked \
    -w /home/dera0219/project_paper4/03_func_struc_annotation/BRAKER/gffread/BRAKER_results_converted.fn

* EggNOG-mapper

BRAKER only showed were the genes were predicted to be and their structure, to see the function of these genes eggNOG-mapper was used. It uses precomputed orthologous groups and phylogenies from the eggNOG database (http://eggnog5.embl.de/) to transfer functional information from fine-grained orthologs only. 

Input: The fastafile generated from gffread along with the gff file from BRAKER.

Output: The expected output was that the functional annotations should be included in a decorated gff file that contained both structural and functional annotations. However the decorated gff file that was created had no annotations at all and the functional annotations could be found in a separate annotations file. For this reason a I wrote a bash script that modified the original gff file so that all commented lines were ignored and the remaining lines, being only the lines of structural annotations, were copied into a new modified.gff file. This was then used as input for eggNOG to see if this would give me a decorated gff file containing both structural and functional annotations. However the results were not improved so I decided to use the results of the first functional annotations.