For improved genome annontation, provided RNAseq data was used. The RNAseq data for the Musang King cultivar was first aligned to the draft assembly using STAR. The fisrt step was to make an index of the draft assembly to accomodate the read mapping (**06_Genome_Annotation_star_indices_run.sh**). Then the reads are aligned to the genome using the draft indices (**06_Genome_Annotation_star_run.sh**). The read alignment could then be used as one of the inputs of BRAKER for the improvement of gene prediction. BRAKER was used for the annotation of the soft-masked draft genome with the aligned RNAseq data used for improved predition (**06_Genome_Annotation_braker_run.sh**). The main BRAKER outputs included GTF annotation files for genes predicted using AUGUSTUS, a gene prediction tool which is trained to predict genes based on training set, a file with predictions made by GeneMark-ES/ET which is a tool for ab initio gene prediction and a GTF file which contains the union of the predictions made by the two methods, this is the file used as the main BRAKER output.

Functional annotation was achieved using the online tool eggNOG-mapper which compares the predicted genes to the eggNOG database to assign function based on orthology to a set of precomputed clusters and phylogenies. The first step is to extract the coding regions predicted by BRAKER from the draft assembly, which was done using the command (**command_line.txt**). The extracted fasta file can then be uploaded online. The output of the analysis includes a CSV table which lists the genes submitted, the e-value and bit-score alignment scores, GO terms assigned to the gene and a general description of the function which is pulled from UniProtKb/SwissProt based on the orthology asignment as well as other information.

**Genome annotation questions:**

● What types of features are detected by the software? Which ones are more reliable a priori?

BRAKER annotates functional regions such as coding regions, exons, introns as well as in some cases start and stop codons. Coding regions can probably be most reliably predicted as they contain many markers (such as indicative selection markers and upstream binding regions) of a coding region over a length of DNA as well as being bounded by start and stop codons. To reliably resolve this into exons and introns can be trickier, one can look at amino acid distributions and selection patterns.

● How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?

              draft   original
CDS:          29432   21064
exon:         29432   25830
intron:       22274   NA
start codon:  5801    NA
stop codon:   5846    NA

Example of cammand used 'awk 'BEGIN{FS="\t"}{print $3}' braker.gtf | grep 'CDS' | wc'. More coding regions and exons have been predicted in the draft assembly when compared to the original paper. 

● Why is it more difficult to do the functional annotation in eukaryotic genomes?

● How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

● How can you evaluate the quality of the obtained functional annotation?

● How comparable are the results obtained from two different structural annotation
softwares?