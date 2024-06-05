## Welcome to the GA_project_paper4 wiki!


Durian is a south east asian fruit with high economic value to asian countries. It is known to have a strong aroma which has made the fruit banned on public transportations. The article by Bin et.al.[1] aimed at creating a genome assembly of the durian fruit and annotating it to potentially find the genes associated with aroma and ripening of the fruit. Despite the fruit having such high economical and agricultural importance it has not been sequenced before and research is needed to gain knowledge about the genetic makeup of the fruit to safeguard the genetic diversity and ensure its sustainable cultivation in economical challenges. For this aim a genome assembly was done for the doran fruit. This project will be aimed at recreating the experiments conducted by Bin Tean et al.[1] for a subset of the genome (one chromosome). This subset will be chromosome 6. 

The project will mostly run in Linux using the high performance computing cluster UppMAX along with some usage of Rstudio. At my disposal I have DNA reads from both PacBio as well as Illumina sequencing along with RNA reads from Illumina sequencing. 

## Research questions
* What are the molecular mechanisms underlying aroma production and fruit ripening in durian?
* Are there specific gene families or pathways associated with key agronomic traits in durian?

## Methods to answer questions
* Read quality check

* Reads preprocessing 

* Genome Assembly  

* Assembly quality assessment 

* Genome Annotation

* Transcriptome Analysis/Differential expression analysis

## Projectplan and deadlines
![Skärmavbild 2024-03-27 kl  15 07 36](https://github.com/denrav99/GA_project_paper4/assets/143640779/72edf469-87a6-4c8a-af21-ce1631bb4f38)

![Skärmavbild 2024-03-27 kl  15 12 19](https://github.com/denrav99/GA_project_paper4/assets/143640779/48ae3bbb-a450-4b29-8415-190a28cd5fa7)

## Data management
I will be storing my data in the following way. Each process step has its own directory and if needed I will create more subfolders to further structure how I store my data. I will keep data and code in separate directories. As the project progresses I will keep tabs of the space the data takes in Uppmax. 

├── 01_preprocessing
│   └── trim_data
├── 02_genome_assembly
├── 03_func_struc_annotation
├── 04_transcriptome_analysis
├── 05_code
└── 06_data
    ├── metadata
    └── raw_data

## Citations

[1]. Teh, B. T., Lim, K., Yong, C. H., Ng, C. C. Y., Rao, S. R., Rajasegaran, V., Lim, W. K., Ong, C. K., Chan, K., Cheng, V. K. Y., Soh, P. S., Swarup, S., Rozen, S. G., Nagarajan, N., & Tan, P. (2017). The draft genome of tropical fruit durian (Durio zibethinus). Nature genetics, 49, 1633–1641. https://doi.org/10.1038/ng.3972






