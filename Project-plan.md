# Research Goal
This research is aimed to assemble and annotate the genome of durian. Durian is an economically valuable fruit in Southeast Asia, studying its genome will help researchers have a better understanding of this species, including its evaluation and synthetic pathways of its sepcial smell.

# Methods and Software
## Reads quality control
In the sutdent manual there is only FastQC used in reads quality control. However, the data used in this research is PacBio long reads data(average read length is 6.2kb) and FastQC is used to check short reads. And in the original artical there isn't any information about which software is used for reads quality control, so this project will temporary use FastQC, and may change to other method if there is any more information.

## Genome Assembly
This project will use long read from PacBio, so Canu is more suitable in this case. According to student manual, this step will take 17h when using 4 cores, but the manual suggest we just use 2 cores, so this step may take up to 34h. 

## Assembly evaluation
This project will repeat the original study. In the original study there is no reference genome, so in this project we should also evaluate the assembly quality without reference genome. In this case QUAST may be a good choice. But in manual there is no reference time for this program.

## Gene annotation
The original study use RNA-seq data to annotate the gene. In order to repeat this step, using BRAKER is a good choice. The reference time for this program is blank, considering other annotation programs take around 2h, this step should have 4h, just in case.

# Time Schedule
* 04.09 Check the raw data, update the plan(if needed)
* 04.10~04.11 Reads qualaty check and start genome assembly
* 04.12 Start assembly evaluation(uncertain about the time needed)
