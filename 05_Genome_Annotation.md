For improved genome annontation, provided RNAseq data was used. The RNAseq data for the Musang King cultivar was first aligned to the draft assembly using STAR. The fisrt step was to make an index of the draft assembly to accomodate the read mapping (**05_Genome_Annotation_star_indices_run.sh**). Then the reads are aligned to the genome using the draft indices (**05_Genome_Annotation_star_run.sh**). The read alignment could then be used as one of the inputs of BRAKER for the improvement of gene prediction. BRAKER was used for the annotation of the soft-masked draft genome with the aligned RNAseq data used for improved predition (**05_Genome_Annotation_braker_run.sh**). The main BRAKER outputs included GTF annotation files for genes predicted using AUGUSTUS, a gene prediction tool which is trained to predict genes based on training set, a file with predictions made by GeneMark-ES/ET which is a tool for ab initio gene prediction and a GTF file which contains the union of the predictions made by the two methods, this is the file used as the main BRAKER output.

Functional annotation was achieved using the online tool eggNOG-mapper which compares the predicted genes to the eggNOG database to assign function based on orthology to a set of precomputed clusters and phylogenies. The first step is to extract the coding regions predicted by BRAKER from the draft assembly, which was done using the command (**command_line.txt**). The extracted fasta file can then be uploaded online. The output of the analysis includes a CSV table which lists the genes submitted, the e-value and bit-score alignment scores, GO terms assigned to the gene and a general description of the function which is pulled from UniProtKb/SwissProt based on the orthology asignment as well as other information.

**Genome annotation questions:**

● What types of features are detected by the software? Which ones are more reliable a priori?

BRAKER annotates functional regions such as coding regions, exons, introns as well as in some cases start and stop codons. Coding regions can probably be most reliably predicted with both ab initio and training set models as they contain many markers of a coding region over a length of DNA (such as indicative selection patterns and upstream promoter regions). On the other hand prediction of exons is aided greatly by having direct evidence in the form of RNAseq data (although in general exons are small in eukaryotes and this makes it harder to correctly predict them).

● How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?

![image](https://user-images.githubusercontent.com/43320908/119224950-37c5bf80-bb01-11eb-85ec-cb2259d9b24a.png)

              draft   original
CDS:          29432   21064
exon:         29432   25830
intron:       22274   NA
start codon:  5801    NA
stop codon:   5846    NA

Example of cammand used 'awk 'BEGIN{FS="\t"}{print $3}' braker.gtf | grep 'CDS' | wc'. More coding regions and exons have been predicted in the draft assembly when compared to the original paper. The paper used a different method of gene annotation, they used Maker with the conbination of the RNAseq data. Maker takes into account aligned RNA data as well as ab initio prediction to then make consensus annotation. BRAKER on the other hand in addition also used gene prediction based on trained data sets, which improve gene annotations for eukaryotes greatly due to the complexity of the gene structure (in contrast to simpler gene structure in prokaryotes). This may also be the reason why the original annotation lacked star and stop codon positions, which are especially hard to predict due to alternative splicing.

● Why is it more difficult to do the functional annotation in eukaryotic genomes?

The structural annotation of eukaryotic genomes is more tricky than prokaryotic ones to begin with. Prokaryotic genomes are much smaller, simpler and easier to annotate as they lack introns. You need a more sophisticated algorithm to be able to distinguish between introns and exons in a eukaryotic genome, this is especially true if one doesn't have RNAseq data. Prediction based on trained sets or ab initio prediction may be used to distinguish between them, usually a combination of both predictions works better. Eukaryotic genomes may also have multiple copies of the same gene, as well as pseudogenes which makes accurate functional annotation more difficult.

● How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

It is understood that by 'hypothetical' gene, the question is asking about the number of genes with unknown function or which may be non coding. The number of genes for which no function description was provided in the eggNOG-mapper CSV output was 336 out of 4446 entries. These genes may not have been experimentally investigated for function yet or the eggNOG database may not have orthologous groups for these genes, especially with these genes coming from a plant genome, it was hard to find information about the coverage of plant genes by the eggNOG orthologous groups database. But it is also likely that some of these genes have been predicted as false positives, short genes are hard to predict and these hypothetical proteins should be filtered by size. These genes could alternatively be be compared to other databases, such as UniProtKB/TrEMBL database or NCBI or if some specific gene need functional annotation, one could try to fold it and see if the structure matches a family of proteins with a generalized function.

● How can you evaluate the quality of the obtained functional annotation?

One could check the certainty of the annotation and the credibility of the research which determined the function of the gene. The e-value (the expected number of random hits with the same score for a database of a particular size) of an annotation is indicative of the certainty of the annotation.

● How comparable are the results obtained from two different structural annotation softwares?

There are different softwares which use different approaches and different combinations of approaches to gene annotation. In general you would expect annotation by different software to overlap for the majority of annotation. Small inconsistencies may have to be checked by hand to see what may have caused them and which annotation is more correct.
