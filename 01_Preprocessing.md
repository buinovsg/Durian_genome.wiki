In this step, provided untrimmed RNAseq reads (SRR6040095_scaffold_06.1.fastq.gz, SRR6040095_scaffold_06.2.fastq.gz) are trimmed using Trimmomatic (script **01_Preprocessing_trimmomatic_run.sh**) and the quality of the reads prior and after to trimming is checked using FastQC using command line (command example in **command_line.txt**). The DNA reads used for the assembly were not trimmed as the Canu assembler performs this task automatically.

**Trimmomatic questions:**

● How many reads have been discarded after trimming?

Out of the original 279 639 306 reads for the file SRR6040095_scaffold_06.1.fastq, 15 910 485 reads were trimmed (module load tinyutils, cat SRR6040095_scaffold_06.1.fastq | awk '{if(NR%4==2) print length($1)}' | sum)

● How can this affect your future analyses and results?

The trimming of low quality reads can improve the error rate in reads which can aid asssembly later in the process of finding overlaps between reads.

● How is the quality of your data after trimming?

The quality of the reads towards the end of sequences was strongly improved by trimming. The low quality at the end of ILLUMINA reads occurs due to phasing which is when a nucleotice blocker is not correcltly removed which prevent the binding of the following nucleotide and leads to the reading of the initial nucleotide twice.

Before

![image](https://user-images.githubusercontent.com/43320908/118518079-126b3700-b738-11eb-96f8-b0129a578eec.png)

After

![image](https://user-images.githubusercontent.com/43320908/118518223-33338c80-b738-11eb-8675-30ab018471f5.png)


● What do the LEADING, TRAILING and SLIDINGWINDOW options do?

LEADING: if a base at the beginning of a read is below a threshold it is removed and the quality of the next is investigated as long the threshold is not reached

TRAILING: if a base at the end of a read is below a threshold it is removed and the quality of the next is investigated as long the threshold is not reached

SLIDINGWINDOW: is the option which will cut a sequence once the average base quality within a sliding window falls below a threshold

**FastQC questions:**

● What is the structure of a FASTQ file?

FASTQ file contains reads, so that for every line of read, there are founr lines in the FASTQ file where the first line starts with an @ and specifies the read identifier, the second line contains the raw sequence, third is a + symbol and the fourth contains the base quality stored, usually stored in ASCII symbols.

● How is the quality of the data stored in the FASTQ files? How are paired reads identified?

FASTQ files store red quality in every fourth line in ASCII characters. Paired reads are identified by either a /1 or /2 after the identifier.

● How is the quality of your data?

The quality of the provided trimmed ILLUMINA genome reads was very high with most reads reaching close to phred score of 40, the quality was sliglty lower at the beginning of the reads.

FastQC for SRR6058604_scaffold_06.1P_fastqc

![image](https://user-images.githubusercontent.com/43320908/118523811-cde29a00-b73d-11eb-9a0b-cf14d9910368.png)

FastQC for SRR6058604_scaffold_06.2P_fastqc

![image](https://user-images.githubusercontent.com/43320908/118523875-dcc94c80-b73d-11eb-8198-93834119673b.png)

● What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?

The slightly lower quality of the first few reads can occur as during the sequencing of these reads in the first few cycles the sequencer is still trying to adapt it's parameters to the sequencing run's base calling.
