In this step, untrimmed RNAseq reads are trimmed using Trimmomatic and the quality of the reads prior and after to trimming is checked.

Trimmomatic questions:

● How many reads have been discarded after trimming?
Out of the original 279 639 306 reads for the file SRR6040095_scaffold_06.1.fastq, 15 910 485 reads were trimmed (module load tinyutils, cat SRR6040095_scaffold_06.1.fastq | awk '{if(NR%4==2) print length($1)}' | sum)

● How can this affect your future analyses and results?
The trimming of low quality reads can imrove the error rate in reads but also it can decrease read length an dread number which can negatively affect assembly contiguity and completeness.

● How is the quality of your data after trimming?
Then quality of the reads towards the end of sequences was strongly improved by trimming.

Before

![image](https://user-images.githubusercontent.com/43320908/118518079-126b3700-b738-11eb-96f8-b0129a578eec.png)

After

![image](https://user-images.githubusercontent.com/43320908/118518223-33338c80-b738-11eb-8675-30ab018471f5.png)


● What do the LEADING, TRAILING and SLIDINGWINDOW options do?

