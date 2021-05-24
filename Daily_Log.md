## 09/04/21

Copying the remote repository to the UPPMAX woring directory.

Writing the project plan.

## 12/04/2021

Writing bash script for running canu; submitting a short job as a test run then submitting a job to run for 2 days JOBID 4409350 (/domus/h1/grbui/DurianProject/analyses/canu_assembly/canu_run.sh)

Info on outputs: https://canu.readthedocs.io/en/latest/tutorial.html#outputs

## 27/04/2021

Running fastqc on the illumina read files, command: 
module load bioinfo-tools
module load FastQC/0.11.9

fastqc -o . ../../../data/raw_data/illumina_data/SRR6058604_scaffold_06.1P.fastq.gz 
-o . ../../../data/raw_data/illumina_data/SRR6058604_scaffold_06.1U.fastq.gz 
-o . ../../../data/raw_data/illumina_data/SRR6058604_scaffold_06.2P.fastq.gz 
-o . ../../../data/raw_data/illumina_data/SRR6058604_scaffold_06.2U.fastq.gz


Checking length of an Illumina fastaq file to see which BWA verison to use, based on length

gunzip SRR6058604_scaffold_06.1P.fastq.gz | awk 'NR%4 == 2 {lengths[length($0)]++} END {for (l in lengths) {print l, lengths[l]}}'

use BWA mem as can use 70bp to 1Mbp read lengths

## 28/04/2021


Running bwa fro PILON using instructions found:https://denbi-nanopore-training-course.readthedocs.io/en/latest/polishing/pilon/mapping.html

Repeating a total of  rounds of polishing, can check nr of changes each time eg. wc pilon_round3.changes


## 03/05/2021

Starting RepeatMasker, cotton is named as a close relative of durian, checking if cotton is in the RepeatMasker database

cd /sw/bioinfo/RepeatMasker/4.1.0/rackham/util

perl queryTaxonomyDatabase.pl -species "cotton"

## 04/05/2021

Starting quast, using unmasked genome

Version 5 wouldn't load (check old_runs with quast output) used version 4.5.2 instead, the output seems to be the same small summary table for both

Downloaded the original genome assembly and extracted scaffold 6 to use for quast analysis

awk -v seq="NW_019168381.1" -v RS='>' '$1 == seq {print RS $0}' GCF_002303985.1_Duzib1.0_genomic.fna > scaffold_6

Making gff for only scaffold 6

grep '^NW_019168381.1' GCF_002303985.1_Duzib1.0_genomic.gff > scaffold_06.gff

RESOLVED ran it in my terminal on RACKHAM

python /sw/bioinfo/quast/5.0.2/rackham/bin/quast.py -t 2 -e -r /home/grbui/DurianProject/data/Paper5_scaffold06/scaffold_6.fasta  -g /home/grbui/DurianProject/data/Paper5_scaffold06/scaffold_06.gff pilon_round4.fasta

## 05/05/2021


Ran quast on command line as version mix up with snowy where version 5.0.2 not available on it. So loaded bioinfo-tools, quast, then

python /sw/bioinfo/quast/5.0.2/rackham/bin/quast.py -t 2 -e -r /home/grbui/DurianProject/data/Paper5_scaffold06/scaffold_6.fasta -g /home/grbui/DurianProject/data/Paper5_scaffold06/scaffold_06.gff pilon_round4.fasta


## 07/05/2021


Renaming pilon polished and masked fasta headers  pilon_round4.fasta.masked from >tig00000016_pilon_pilon_pilon_pilon to >tig00000016

cd /home/grbui/DurianProject/analyses/03_genome_correction/repeat_masking

sed '/^>/ s/_.*//' pilon_round4.fasta.masked > durian.contig.masked.fasta

Go back to 01_preprocessing and trim untrimmed RNAseq files /home/grbui/DurianProject/data/raw_data/transcriptome/untrimmed and check quality before and after

## 08/05/2021

Running TRIMMOMATIC on the untrimmed RNAseq data using intructions found here http://www.usadellab.org/cms/?page=trimmomatic

fasqc both original and newly trimmed RNA seq reads to check for improvement

Using the provided trimmed and the newly trimmed RNA seq file to create a BAM file for BRAKER; alignment to reference genome done using STAR

## 09/05/2021

Successfuly finished running BRAKER

creating cds file in /home/grbui/DurianProject/analyses/05_genome_annotation/eggnog_mapper

module load bioinfo-tools

module load cufflinks

gffread -g /home/grbui/DurianProject/analyses/03_genome_correction/repeat_masking/durian.contig.masked.fasta -x durian.contig.masked.CDS.fasta 

braker_analysis/braker/braker.gtf

this also created a durian.contig.masked.fasta.fai file in the directory of the genome

## 11/05/2021

Trie running htseq by inputiing all RNAseq files at once but kept getting an error also had to mode to project directory as I ran out of space on my local disk

Wrote a scripts which made alignment files for each pair end read RNA seq file pair and then counted gene expression, found here:

/crex/proj/g2021012/nobackup/gretbuin/htseq/separate_RNAseq/

/crex/proj/g2021012/nobackup/gretbuin/htseq/separate_htseq/

## 12/05/2021

Installed Deseq on local PC as would't work on UPPMAX.

## 15/05/2021

Used local machine to analyse counts and to visualize them.

## 18/05/2021

Ran BUSCO on the draft assembly.

## 19/05/2021

Ran BUSCO on the published scaffold assembly to compare to draft

## 22/05/2021

Running Canu using different parameters

