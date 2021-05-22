**BUSCO**

The genome completeness was assessed using BUSCO. BUSCO compares the genes assembled in a genome to a set of Benchmarking Universal Single-Copy Orthologs (BUSCOs) which are genes which are expected to be found in a newly assembled genome in single copy. BUSCOs have been based on OrthoDB database of orthologs and contain sets or six fifferent phylogenetic clades. The sets of genes have been selected by looking for orthologs present in single copy across hundreds of genomes, such that when a new genome is sequenced from a clade, these genes should be present in single copy. BUSCO assesses the quality of the gene assesmbly by first open reading frames in the assembly using HMMER hidden Markov models and de novo gene prediction with Augustus. BUSCO then compares the annotated genes with its database to determine mow many of the expected orthologs are present in one or more copies, how many are absent and mow many are fragmented.

As we are not working with the full genome assembly, it would not be informative to use BUSCO only on the draft assembly as we would would expect most the the orthologs BUSCO is looking for to be absent anyway. A way to complement the analysis is to also use BUSCO to assess the gene assembly completeness of the original scaffold assembly to compare to our assembly. BUSCO was run on the two assemblies with the embryophyta clade database specified as a taxonomic reference of the assemblies (**07_Extra_Analyses_busco_draft_run.sh**, **07_Extra_Analyses_busco_original_run.sh**).

BUSCO output included a able summary of the ortholog search:

![image](https://user-images.githubusercontent.com/43320908/119228103-b88cb780-bb11-11eb-9182-0da39008ff37.png)

BUSCO summary table for the draft assembly fo scaffold 6

![image](https://user-images.githubusercontent.com/43320908/119228143-e70a9280-bb11-11eb-8db6-51795ecab2a3.png)

BUSCO summary table for the original assembly fo scaffold 6

