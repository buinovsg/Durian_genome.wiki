The genome assembly was produced using Canu assembler which is specialized in the long read de novo assemblies. The provided PacBio read file (SRR6037732_scaffold_06.fq.gz) was used as input. The estimated length of the assembly, which needs to be specified for the estimation of read coverage by Canu, was the length of scaffold 6 from the original assembly (https://www.ncbi.nlm.nih.gov/Traces/wgs/NSDW01?display=contigs). The script for running the assembly can be found in the Code section as **02_Genome_Assembly_canu_run.sh**.

The assembly process using Canu returned an assembly report detailing changes made to raw data during correction and trimming, assembly parameters, reads and contigs not assembled into the final assembly and fasta files of final assembled contigs and unitigs.

**Assembler questions:**

● What information can you get from the plots and reports given by the assembler (if you get any)?

Canu assembler output a GFA graph containing the contig graph. It also outputs a file called durian.report. The file contains histograms of read lengths and of kmers in raw and corrected reads, proportion of reads with overlaps, expected number of reads to be corrected, information about reads which are too short to correct, information about the trimming process. It also includes tables with summary of read number and sizes in assembled contigs, sequences found as bubbles and unassembled after both unitig construction and concensus generation.

● What intermediate steps generate informative output about the assembly?

Steps such as overlap between reads, read correction and trimming can be informative as to how much work Canu had to do to the raw data before the actual assembly.

● How many contigs do you expect? How many do you obtain?

We would expect to optain 65 contigs as this is the number of sequences connected by gaps in scaffold 6 produced by the authors (as we haven't introduced paired data to bridge gapping).

I've extracted scaffold 6 from the original full genome assembly

awk -v seq="NW_019168381.1" -v RS='>' '$1 == seq {print RS $0}' GCF_002303985.1_Duzib1.0_genomic.fna > scaffold_6.fasta

then counted number of sequences separated by N's (adapted from http://seqanswers.com/forums/showthread.php?t=8693)

sed -e 's/>.*/n/' scaffold_6.fasta | tr -d '\n' | tr -s 'N' | tr -d 'ACGTacgt' | wc -c

In my assembly I assembled 942 contigs (number of sequences in the assembly fasta file).

● What is the difference between a ‘contig’ and a ‘unitig’?

Unitigs consist of reads which all have been found to overlap one another without conflict with other reads, they are very high confidence contigs. Contigs are made using overlapping unitigs.

● What is the difference between a ‘contig’ and a ‘scaffold’?

Scaffolds are made by arranging contigs based on the overlap between the contigs and paired reads. Scaffolds contain gaps (due to unsequenced parts of the paired reads, the length of which is known), contigs do not contain gaps.

● What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?

K-mers are subsequences from a sequence, they are extracted via a sliding window of a chosen size which extracts subsequences from a sequence. K-mers are usefull when looking for overlaps between many sequences. For a very low k-mer size one risks of getting a very large number of overlaps, whereas if the size is too big you risk missing overlaps.

● Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

Different sequencing methods can make different errors in calling the bases being sequenced. Generally speaking, Canu uses overlapping sequences to find error patterns and corrects the conflicting reads with the consensus read. 

● How different do different assemblers perform for the same data?

I have only tried the Canu assembler as it is designed for de novo long-read assemblies. Other assemblers which have not been specifically designed for long reads I would expect to produce assemblies with lower contiguity/completeness as well as not being as computationally efficient for trying to solve assembly graphs.

● Can you see any other letter appart from AGTC in your assembly? If so, what are those?

No, only AGTC (grep -v '^>' durian.contigs.fasta | sed -e "s/./\0\n/g"  | sort -u) (would usually find N for gaps but I have none as I have not used any pair end data).
