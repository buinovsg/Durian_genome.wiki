Differential expression analysis was used in order to look at the general differences between gene expression between two Durio zibethinuscultivars Musang King and Monthong for the plant arils. Firtsly the RNAseq data had to be processed prior to analysis. HTSeq was used to count the number of reads which unambiguously map genes. Three replicates of RNAseq data generated from the arils of each cultivar were first used to create expression count data. In order to map the reads to the draft, a genome index had to be used. This index was created during the genome annotation step (**05_Genome_Annotation_star_indices_run.sh**) and was reused for this purpose. STAR was then used to create coordinate-sorted BAM files which stored the alignment of the paired Illumina RNAseq data, which was done seperately for each replicate (**06_Differential_Expression_star_htseq_run.sh**). These alignment files were then used to create count tables using htseq-count with the gtf file created using BRAKER (this file had to be modified to remove rows which did not contain 'gene_id' (**command_line.txt**)) (**06_Differential_Expression_htseq_run.sh**).

**HTseq questions:**

- What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?

Distribution of counts per gene between the 6 replicates is very variable, some histograms for some gene is shown below

![image](https://user-images.githubusercontent.com/43320908/119269304-44c4da80-bbf7-11eb-9127-b5499649a357.png)

It appears that a lot of the genes are either expressed in very low counts or in high counts, but not in the intermediate range. This may be because genes a usually on or off. The high counts may indicating a gene which is being actively translated. The very lowly expressing genes (with expression of less than 10counts for example) may be noise in the data. Genes with an average count of 10 have been filtered from the data but this would not remove genes where only some of the samples have very low read count. 
Below is a table showing the fraction of the genes for which the different replicates had counts higher than 0:

![image](https://user-images.githubusercontent.com/43320908/119270552-83f62a00-bbfd-11eb-8e19-188619af5cbb.png)

Most genes are expressed (count more than 0) in all replicates except for a Monthong replicate which only expresses 708 out of 2495 genes. It seems that in general Monthong had less expression across the genes than Musang king. It is hard to tell from this analysis what counts indicate an expressed gene and there is not a simple answer. The reads should at least be normalized by the lengths of the genes (as longer genes will of course produce more reads) and could also be normalised to the total number of reads from the sample (TPM) to be able to compare relative expression levels.



Bioconductor DESeq2 R package was then used to perform the differential expression analysis using the generated expression count tables (**06_Differential_Expression_deseq_run.R**). The data was imported and genes with total expression lower than 10 counts was removed with Musang King cultivar set as a reference for the analysis. A log fold change plot was made to illustrate the relative expression differences between the cultivars

![image](https://user-images.githubusercontent.com/43320908/119267056-73d64e80-bbed-11eb-8337-b3db160afa5a.png)

The count data was then transformed using variance stabilizing transformation prior to a PCA plotting

![image](https://user-images.githubusercontent.com/43320908/119271411-aa1dc900-bc01-11eb-8588-da3868260ccd.png)

To account for multiple testing, an inbuilt function was used to apply Benjamini-Hochberg method with an FDR set to 0.05. It was found that out of 2495 considered genes 8 genes were significantly upregulated, 16 significantly downregulated, 35 outliers were found and 1209 genes had low counts.

![image](https://user-images.githubusercontent.com/43320908/119267511-3c68a180-bbef-11eb-94b8-8aff0e821a46.png)

**DESeq questions:**

- If your expression results differ from those in the published article, why could it be?

The log fold change plot indicates that genes in arils of Monthong cultivar are expressed relatively less than in Musang King. This agrees with the research in the article, where the authors found upregulation of sulfur-, ripening-, and flavor-related pathways in Musang King which also agrees with the stronger taste and smell found in this cultivar.

- How do the different samples and replicates cluster together?

![image](https://user-images.githubusercontent.com/43320908/119338264-121af080-bc90-11eb-9da5-22257af33f4d.png)

The samples cluster close together along PC1, which captures 77% of the variance, with an exception of a Monthong replicate which seems te be an outliar in the pattern. This may be the Monthong replicate with the lowest expression levels (0.28 of genes having counts higher than 0), but due to the nature of specific data structures used in the DESeq package it was hard to check which replicate is the outliar. The samples distribute without an overlap acorss PC2, however they do not cluster and are rather spread out along it.

- What effect and implications has the p-value selection in the expression results?

The p-value must be corrected for multiple testing to make sure that the number of observed false positive significant expression differences would have to be 5%. As we are essentially testing thousands of hypotheses at once, it is likely to get a large amount of false positives and this has to be corrected.

- What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?

q-value is used in multiple hypothesis testing to account for the positive false discovery rate. The more things you are testing the more likely it is for you to get a false positive result, which has to be corrected especially in the case of differential expression analyses in which we are essentially testing thousands of hypotheses at once. q-value should be used in the context of this analysis.

- Do you need a normalization step? What would you normalize against? Does DESeq do it?

DESeq results function automatically normalizes mean of normalized counts as a filter statistic which optimizes the number of adjusted p values lower than a significance level alpha. This is needed to make the samples more comparable between replicates and across groups.

- What would you do to increase the statistical power of your expression analysis?

More biological replicates is the main way one could increase statistical power, technical replicates would not work.