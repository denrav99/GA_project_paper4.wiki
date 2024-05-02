* HtSeq

To see how many RNA-reads were mapped back to the genome and where they were mapped to, HtSeq was used. This is done with the purpose of seeing which parts of the genome is more or less expressed. 

Input: All of the BAM files containing mapped reads along with the gff3 file produced from BRAKER. 

Output: One txt file for each RNA sample containing all of the exons found by BRAKER and counts of how many reads were mapped to that specific attribute. 

* DESeq2 

The R package DESeq2 was used for the differential expression analysis and generation of plots. The difference in expression of genes in the samples were analyzed for both the conditions cultivar and tissue type.. 

![PCA_tissue](https://github.com/denrav99/GA_project_paper4/assets/143640779/e68c2435-4f71-4fea-a0b5-7580ffe28444)

![Hetmap_tissue_correct](https://github.com/denrav99/GA_project_paper4/assets/143640779/f2cf507f-69c6-4cc2-896b-88936064adb6)

![Volcanoplot_tissue](https://github.com/denrav99/GA_project_paper4/assets/143640779/d4d7979f-f888-497c-a73a-0306f473e4a8)

![PCA_cultivar](https://github.com/denrav99/GA_project_paper4/assets/143640779/4e400a7f-f171-4844-9add-8b170073c2be)

![Heatmap_cultivar](https://github.com/denrav99/GA_project_paper4/assets/143640779/1a5c890c-e495-4c93-ac67-8a58a72e8abd)

![Volcaoplot_Cultivar](https://github.com/denrav99/GA_project_paper4/assets/143640779/d5f105ef-5795-4b39-98c6-dec9be1e7b22)



