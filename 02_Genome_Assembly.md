Assembler questions:

● What information can you get from the plots and reports given by the assembler (if
you get any)?

Canu assembler output a GFA graph containing the contig graph. It also outputs a file called durian.report. The file contains histograms of original lengths and of kmers in raw and corrected reads, proportion of reads with overlaps, expected number of reads to be corrected, information about reads which are too short to correct, information about the trimming process. It also includes tables with summary of reads number and sizes of assembled contigs, sequences found as bubbles and unassembled after both unitig construction and concensus generation.

● What intermediate steps generate informative output about the assembly?

Steps such as overlap between reads, read trimming and correction and information about the assembly of the untitigs and about the final assembly.

● How many contigs do you expect? How many do you obtain?

Ideally we should ideally have a single contig due to the nature of the raw data provided (we know that the data was assembled into a single contig in the paper). Our assembly contains 942 contigs (prior to polishing with short reads).

● What is the difference between a ‘contig’ and a ‘unitig’?

Unitigs consist of reads which all have been found to overlap one another without conflict with other reads. Contigs are made using overlapping unitigs.

● What is the difference between a ‘contig’ and a ‘scaffold’?

Scaffolds are made by arranging contigs based on the overlap withween the contigs and mate pair reads. Scaffold contain gaps (due to unsequenced parts of the mate-pair reads, the length of which is known), contigs do not contain gaps.

● What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?

K-mers are subsequences from a sequence, they are extracted via a sliding window of a chosen size which extracts subsequences from a sequence. Kmers are usefuls when looking for overlaps between many sequences. For a very low k-mer size one risks of getting a very large number of overlaps, whereas if the size is too big you risk missing overlaps.

● Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?

Different sequencing methods can make different error in calling the bases being sequenced. Canu uses overlapping sequences to find error patterns and applies this information to individual reads. 

● How different do different assemblers perform for the same data?

I have only tried Cany assembler as its designed for de novo long-read assemblies. Other assemblers which have not been specifically designed for long reads I would expect to produce assemblies with lower contiguity/correctness.

● Can you see any other letter appart from AGTC in your assembly? If so, what are
those?

No, only AGTC (grep -v '^>' durian.contigs.fasta | sed -e "s/./\0\n/g"  | sort -u) (would usually find N for gaps but I have none as I have not used any pair end data).
