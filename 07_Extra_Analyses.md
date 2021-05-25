**BUSCO**

The genome completeness was assessed using BUSCO. BUSCO compares the genes assembled in a genome to a set of Benchmarking Universal Single-Copy Orthologs (BUSCOs) which are genes which are expected to be found in a newly assembled genome in single copies. BUSCOs have been based on OrthoDB database of orthologs and contain sets or six different phylogenetic clades. The sets of genes have been selected by looking for orthologs present in single copy across hundreds of genomes, such that when a new genome is sequenced from a clade, these genes are expected to be present in single copy. BUSCO assesses the quality of the gene assesmbly by comparing annotated genes with its database to determine how many of the expected orthologs are present in one or more copies, how many are absent and how many are fragmented.

As we are not working with the full genome assembly, it would not be informative to use BUSCO only on the draft assembly as we would would expect most the the orthologs BUSCO is looking for to be absent anyway. A way to complement the analysis is to also use BUSCO to assess the gene assembly completeness of the original scaffold assembly to compare to our assembly. BUSCO was run on the two assemblies with the embryophyta clade database specified as a taxonomic reference of the assemblies (**07_Extra_Analyses_busco_draft_run.sh**, **07_Extra_Analyses_busco_original_run.sh**).

BUSCO output included a table summary of the ortholog search. The table lists the numbers of complete (single and duplicated (mora than one copy)), fragmented and missing expected orthologs :

![image](https://user-images.githubusercontent.com/43320908/119228103-b88cb780-bb11-11eb-9182-0da39008ff37.png)

BUSCO summary table for the draft assembly for scaffold 6

![image](https://user-images.githubusercontent.com/43320908/119228143-e70a9280-bb11-11eb-8db6-51795ecab2a3.png)

BUSCO summary table for the original assembly for scaffold 6

Overall, BUSCO has predicted 7 more genes in the draft assembly than in the original, however all complete BUSCOs identified in the original were single copies whereas fewer single copy BUSCOs were identified in the draft and 18 genes were classed as duplications. Both assempblies contained same amount of fragmented genes (this is likely due to some coverage or error bias in the original data, as both assemblies are covered by the same raw reads). The fact that more genes could be indentified as BUSCOs in the draft assembly may be an indicator of higher completeness, however it is also expected not to have a high number of duplicates as BUSCOs are evolving under single copy control, thus these are most likely to be erroneous assemblies.  Since the draft assembly is approx. 10 Mbp longer than the original, some of the genes may have meen assembled twice in the draft assembly and located in this addictional assembled stretch, which would also explain why they are found as duplications. Overpolishing using Pilon over four runs may have also played a role in in the duplicates found in the draft assembly, potentially overpolishing may have overcorrected some genes which should have been different genes but turned more similar than different (https://doi.org/10.3389/fpls.2020.00624). It would be informative to check whether the single copy genes found by BUSCO in the two genomes represent the same ganes, and how accurate they are to one another and also how the duplicates found in the draft assembly relate to both sets of single copy orthologs.


**CANU**


The correction step in Canu looks at read differences within overlaps and corrects mismatched read based on consensus whilst prioritising reads with higher quality. The trimming step overlaps the corrected reads and removes sequences not supported by others to at least a certain tool-specified depth, error and minimum length. Hairpin adapter are also removed in the step. Reads are trimmed to largest supported length. The trimming step can increase the contiguity of the final assembly and reduce computational time taken by the assembler. The draft long read genome assembly was additionally performed skipping the trimming step in the assembly and assembling allowing for different error rates between overlaps to observe its effects.

The alternative assemblies skipped the trimming step while still correcting the reads and assebmbling two alternative assemblies based on these reads, using alternative stringencies on which overlaps to use, with stringencies set to 0.039 and 0.075. This specifies the error allowed between the overlaps of two reads, expressed as a fraction. The stingencies are usually adjusted based on how much coverage you have. The coverage of corrected reads was 37.33X and a small adjustments was made to the stringencies to compare effects on assembly. The two asemblies were then eveluated using QUAST with reference to the scaffold 6 assembly completed in the original article (**07_Extra_Analyses_canu_no_trim_run.sh**). A part of the QUAST evaluation for the two assemblied can be seen below:

![image](https://user-images.githubusercontent.com/43320908/119319011-3c61b380-bc7a-11eb-8b4f-31bfa4526610.png)

As would be expecter, a higher allowed overlap error rate resulted in a decrese in number of contigs and a longer largest contig. Thus the N50 measure was also longer as expected, as a larger error allowance allowed Canu to join more of the reads together to form longer contigs. The N75 values seemed relatively similar, although L75 was higher in the assemly based on lower overlap error, which may be related to the higher number of contigs in the assembly overall due to more stringent criteria for connecting reads. 

However, for the comparison of the assemblies the misassemblies may be the most informative and indicative as the higher error rate would allow for a higher error in the positioning of the reads in the assembly. Overall, the higher overlap error rate resulted in a higer number of misassemblies, which are defined in QUAST sources as:

misassemblies is the number of positions in the contigs (breakpoints) that satisfy one of the following criteria:

-the left flanking sequence aligns over 1 kbp away from the right flanking sequence on the reference (relocation);

-flanking sequences overlap on more than 1 kbp (transversion);

-flanking sequences align to different strands or different chromosomes (translocation);

The number of misassemblies in the assembly with higher overlap error was slightly higher, although the number of contigs in which the misassbemlies occured was the same for both assemblies, indicating that that the locations are more related to the structure of the raw data than to the change in allowed error in overlaps. One of the bigger differences is the higher number of local misassemblies (relocations by <1 kpb) in the assembly with higher allowed overlap error rate. This could be a direct result of the higher allowed error in the positioning of reads in a contig based on overlap similarity. Although overall, based on values like N50 and NG50 is would seem that the assemby with higherallower overlap error is more contiguous, it also comtains more misassemblies. For complete comparison between the assemblies their completeness and correctness, not just contiguity should be assessed, however this is outside of the scope of this analysis.
