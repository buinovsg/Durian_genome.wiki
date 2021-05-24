The assembly quality (quality assessment was performed on the assembly prior to repeat masking) was done using the tool QUAST. The original assembly of scaffold 6 was used as a reference for the evaluation of the draft assembly and the script for the analysis can be viewed **04_Genome_Quality_quast_run.sh**. The summary of the evaluation was output in the report.txt file, furthermore plots of cumulative draft assembly length per contig with respect to the reference assembly as well as a histogram of the GC content distributions in the draft contigs (see below) were produced (more plots were produced but not all shown here).

![image](https://user-images.githubusercontent.com/43320908/119017079-e996ac00-b99a-11eb-9ce9-205ec3ce3547.png)

![image](https://user-images.githubusercontent.com/43320908/119017199-08953e00-b99b-11eb-939a-6d803334b556.png)

![image](https://user-images.githubusercontent.com/43320908/119397355-4ca77c00-bcd6-11eb-98ac-88ddeb3c4d96.png)


**Assembly evaluaion questions**

● What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

For a set of contigs ordered in size, N50 measures the length of the contig which falls at the half-way point of the lenths of all the contigs. N90 is the length of the contig which falls at the 90% of the full length of the ordered contigs, counting from the largest contig. L50 measures the number of the largest contigs which would be required to acieve half the length of all the contigs. When one is assessing an assembly, they look at completeness, correctness and contiguity. The research question may be what determines what's most important. For example if the genome is being sequenced in order to infer something about the gene content, completeness of the sequenced genes might be most important, BUSCO can be used to assess this.

● How does your assembly compare with the reference assembly? What can have caused the differences?

There are some differences observed between assemblies.Our assembly was about 10 Mbp longer than the reference. Out of 942 contigs in the draft genome, 206 contains misassemblies (which look at relocations, translocations and inversions). There are 954 local misassemblies (smaller, more localised version of misassemblies), 149 unaligned contigs (they contained one misassembly and more than half of the contig could not be mapped to the reference), 771 mismatches per 100 kpb as well are some of the differences. Although overall 97.9% of the draft genome was aligned to the reference. The differences may be largely due to the fact that we were only using a subset of the data used to generate the original assembly. Also, the reference assembly was assembled using FALCON, which was shown to produce a better assembly, whereas we assembled our assembly using generic Canu commands. It may have been useful to tweak some assembly parameters, such as the error allowed between sequences when reads are overlapped for assembly.

● Why do you think your assembly is better/worse than the public one?

Our assembly is probably worse. Firstly it is not assembled into a single scaffold as was the public one. The public assembly was initially assembled with both Canu and the FALCON pipeline, the latter providing better contiguity and N50 whereas we used Canu. The public genome was also screened for contamination (maybe the reads provided to us were were the screened ones so then it wouldn't be a factor).
