Differential expression analysis was used in order to look at the general differences between gene expression between two Durio zibethinuscultivars Musang King and Monthong for the plant arils. Firtsly the RNAseq data had to be processed prior to analysis. HTSeq was used to count the number of reads which unambiguously map genes. Three replicates of RNAseq data generated from the arils of each cultivar were first used to create expression count data. In order to map the reads to the draft, a genome index had to be used. This index was created during the genome annotation step (**05_Genome_Annotation_star_indices_run.sh**) and was reused for this purpose. STAR was then used to create coordinate-sorted BAM files which stored the alignment of the paired Illumina RNAseq data, which was done seperately for each replicate (**06_Differential_Expression_star_htseq_run.sh**). These alignment files were then used to create count tables using htseq-count with the gtf file created using BRAKER (this file had to be modified to remove rows which did not contain 'gene_id' (**command_line.txt**)) (**06_Differential_Expression_htseq_run.sh**).

Bioconductor DESeq2 R package was then used to perform the differential expression analysis using the generated expression count tables. The data was imported and genes with total expression lower than 10 counts was removed with Musang King cultivar set as a reference for the analysis. A log fold change plot was made to illustrate the relative expression differences between the cultivars

![image](https://user-images.githubusercontent.com/43320908/119267056-73d64e80-bbed-11eb-8337-b3db160afa5a.png)

The count data was then transformed using variance stabilizing transformation prior to a PCA plotting

![image](https://user-images.githubusercontent.com/43320908/119267190-c879c980-bbed-11eb-8ef8-40c0938bfd4d.png)

To account for multiple testing, an inbuilt function was used to apply Benjamini-Hochberg method with an FDR set to 0.05. It was found that out of 2495 considered genes 8 genes were significantly upregulated, 16 significantly downregulated, 35 outliers were found and 1209 genes had low counts.

![image](https://user-images.githubusercontent.com/43320908/119267511-3c68a180-bbef-11eb-94b8-8aff0e821a46.png)

