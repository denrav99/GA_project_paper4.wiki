* HtSeq

To see how many RNA-reads were mapped back to the genome and where they were mapped to, HtSeq was used. This is done with the purpose of seeing which parts of the genome is more or less expressed. 

Input: All of the BAM files containing mapped reads along with the gff3 file produced from BRAKER. 

Output: One txt file for each RNA sample containing all of the exons found by BRAKER and counts of how many reads were mapped to that specific attribute. 

* DESeq2 

The R package DESeq2 was used for the differential expression analysis and generation of plots. The difference in expression of genes in the samples were analyzed for both the conditions cultivar and tissue-type. 

Figure 7. Top 10 differentially expressed genes for both tissue-type design and cultivar design. 

![Skärmavbild 2024-05-06 kl  17 14 41](https://github.com/denrav99/GA_project_paper4/assets/143640779/9e1b3d84-e5bd-4f85-abb5-42496f3cb7fc)

Figure 8. PCA plot post differential expression analysis.

![PCA_plot_correct](https://github.com/denrav99/GA_project_paper4/assets/143640779/12a98e58-b995-43b8-b131-f0e5d3c4a250)

This PCA plot shows the separation between the samples based on what tissue-type they were sampled from(aril, leaf, root, stem), as well as the different cultivars. Along PC1 we can clearly see a separation between the samples of aril type from leaf, root and stem. This separation contributes to 75% of the total variation between the samples indicating that this separation is substantial. We can also see that the Monthong samples seem to be very close to each other in the plots whilst the Musang King samples are more dispersed. This could indicate that the Monthong cultivar has less biological variation than the Musang King cultivar. 

Figure 9. Heatmap of tissue design of differential expression analysis.

![Heatmap_tissue_correct_names](https://github.com/denrav99/GA_project_paper4/assets/143640779/6b1b1e9f-d96e-4bf7-a653-55ef3be2abaa)

In this heatmap of the tissue design we can clearly see a difference in gene expression between fruit and non-fruit samples which confirms what the PCA showed. It seems that non-fruit samples have high expression levels of g3242 and g3052 and low expression levels for the remaining genes. For fruit samples the vice versa seem to be indicated. This plot is only generated for the to 10 differentially expressed genes based on the rlog values (see figure 7). 

It seems as if though the non-fruit samples have higher expression levels for transcription factors than the fruit samples. Dehydration responsive element binding proteins (DBPs) and transcription factors from the protein family WRKY are proteins involved in enhancing plant tolerance to biotic and abiotic stresses. 

When looking at the fruit samples we can see that g998, OLE16 seem to be very highly expressed for two of the fruit samples and moderetly expressed for remaining fruit samples. The OLE16 gene, also known as Oleosin 16, is a gene that codes for a protein called oleosin. Oleosins are a class of proteins found in plants, particularly in oil-rich seeds such as the durian Durian. They play a crucial role in stabilizing lipid bodies or oil bodies within the seed cells. The fact that this gene is has different expression levels between fruit and non-fruit is reasonable since seed cells are not a part of non-fruit parts of the Durian plant. In the original experiment by Bin Tean et al. lipid pathways were also found to be up-regulated in the Durian fruit. None of these genes seem to have any association to ethylane or sulfur which in the paper was described as contributors to the aroma. That I did not find these genes in my experiment may be due to technical reasons such as missing annotations or that maybe some RNA reads are missing due to the filtering of them sorting them away. 

Figure 10. Vulcano plot of tissue design of differential expression analysis. 

![Volcanoplot_tissue](https://github.com/denrav99/GA_project_paper4/assets/143640779/d4d7979f-f888-497c-a73a-0306f473e4a8)

The vulcano plot shows the LogFold value on the x-axis and the adjusted p-value on the y-axis which tells us if there is a difference in expression of individual genes (either lower or higher expression) and if the difference is significant. This plot shows us that there seem to be differences in expression in both directions between fruit and non-fruit samples. Some genes have significantly lower expression and some significantly higher along with some genes that fall under the dotted line indicating the log value of the significance threshold. 

Figure 11. Heatmap of cultivar design of differential expression analysis.

![Heatmap_cultivar_with_correct_names](https://github.com/denrav99/GA_project_paper4/assets/143640779/71ed10d8-885f-4518-b039-61e2621a69eb)

This heatmap of gene expression clearly shows 3 separations in the gene expressions between the samples. These separations are due to the differences in fruit vs non-fruit samples aswell as the fruit samples coming from different cultivars. In this map we can see indications of differences in gene expression between cultivars as well as the tissue types. It seems as the expression of genes 1039 and 2119 have higher expression levels for the Monthong cultivar and genes 1217, 1087, 3049 and 1244 seem to have higher expression for at least two of the Musang King samples. The pattern of the Monthong - aril samples being more similar to each other can also be seen in this heatmap which makes me more confident that there is more biological variation within the Musang King cultivar than in the Monthong cultivar. 

Figure 12. Vulcano plot of cultivar design of differential expression analysis.

![Volcano_plot_cultivar_correct](https://github.com/denrav99/GA_project_paper4/assets/143640779/7ae036e7-e905-4556-b6bf-da8d2afa9a3d)

In this volcano plot of the tissue design all non-fruit samples were excluded in the differential expression analysis for the purpose of balancing the experimental design so that the differences in Log2Fold values we see are in fact due to the different cultivars and not due to the samples coming from fruit or non-fruit tissue. In this plot we can see that some genes have different expression levels in both directions over the significance level indicated by the dotted line. However not as many as for the tissue design. This indicated that there seem to be bigger differences in gene expression between different tissues of the fruit than between the different cultivars.

#### Conclusions
From this replication of a subset of the original experiment conducted by Bin Tean et al. I could not confirm any differences in gene expression between different tissue types or different cultivar of the Durian fruit for genes associated to the aroma of the fruit. 

I could however show that there seem to be a substantial difference in gene expressions generally between fruit vs. non-fruit parts of the Durian fruit. I could also show that it seems that the Monthong cultivar displays less biological variation within them than what the Musang King cultivar shows. 

