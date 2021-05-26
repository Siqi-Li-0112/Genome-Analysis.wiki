# FastQC related
## What is the structure of a FASTQ file?
A FastQC file can have many sequences. Each sequences will have first line as sequence identifier, containing sequence information like ID and description, then the nucleotide sequence, the last line will be quality sequence. Each char will repersent the quality score to corresponding nucleotide. And there is a optional third line also contain sequences description informations.

## How is the quality of the data stored in the FASTQ files? How are paired reads identified?
Quality of each base is evaluated as error probability (P), then p is transformed into Q value (for Illumina as an example, Q=-10*lg(P)), then Q plus 33 or 64 and get a new value, use ASCII table find the char that repersent this value and use this char in FastQ file to repersent the quality. Paired reads will be marked with 1 or 2 in sequence identifier line.

## How is the quality of your data?
For Illumina reads they are very good. For RNA-seq reads they are generally good but still can be improved after trimming.

## What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?
There is some low quality base at the start of each sequence. This might be caused by the sequenator, they are not very stable at the begining of sequencing process. Introducing these low reads to the following analysis may slow down the genome assembly or cause problem whem mapping these reads to the genome.

# Trimming related
## How many reads have been discarded after trimming?
Take RNA-seq reads as an example, my input has 13044149 sequences, and after trimming the output has 13036261 sequences.

## How can this affect your future analyses and results?
By removing low quality reads, it can speed up the genome assemblying and reducing miss-mapping in following analysis.

## How is the quality of your data after trimming?
Improved a little bit. The quality before trimming is good enough.

## What do the LEADING, TRAILING and SLIDINGWINDOW optionsdo?
LEADING: Cut bases off the start of a read, if below a threshold quality
TRAILING: Cut bases off the end of a read, if below a threshold quality
SLIDINGWINDOW: Performs a sliding window trimming approach. It starts scanning at the 5‟ end and clips the read once the average quality within the window falls below a threshold. 

# Genome assembly related
## What information can you get from the plots and reports given by the assembler(if you get any)?
Canu provide a report file. In this file I can check the raw data quality and their quality after trimming (canu automaticly trimmed them), and also information like the total length of input, how many contigs I get after assembly and their total length, etc.

## What intermediate steps generate informative output about the assembly?
No intermediate steps in my project.

## How many contigs do you expect? How many do you obtain?
No expection. For Canu I got 625 contigs and 126 bubbles, after corrected by Pilon I got 751 contigs. Pilon doesn't provide report, the meta data of Pilon I used here is using MUMmer to analysis Pilon result, and probably MUMmer doesn't distinguish contigs and bubbles.

## What is the difference between a ‘contig’ and a ‘unitig’?
Unitig: fully consistent with all the data including reads, overlaps, and mate constraints, can be considered as a special contig.
Contig: a set of reads, a layout that includes all the reads and leaves no gaps, a multiple sequence alignment of the reads, and a consensus sequence. One contig can cover serval unitigs.

## What is the difference between a ‘contig’ and a ‘scaffold’?
Scaffold is an ordered set of contigs and their gap distances.

## What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small k-mer? And a big k-mer?
K-mers are subsequences of given sequence with length of k. In my project canu automaticly choose k-mer of 22. Small k-mer can reduce the memory requirement when doing assembling, but can will increase the path ambiguities. High k-mer will increase memory demand but will decrease the path ambiguities, but it may also generate more small contigs.

## Some assemblers can include a read-correction step before doing the assembly. What is this step doing?
In Canu is to find high-error overlaps and generate corrected sequences for subsequent assembly. 

## How different do different assemblers perform forthe same data?
In my project I only tried Canu, Pilon is used to corrected the assembly but not assemble it. So I can't answer this question.

## Can you see any other letter appart from AGTC in your assembly? If so,what are those?
In my case, excpet for sequence identifier and informations for each contigs, no.
