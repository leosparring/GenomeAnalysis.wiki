# Overview
## Goals
The purpose of this study is to determine fitness of vancomycin-resistant enterococcus faecium. In order to do this, the genome has to be assembled,
## Type of sample
## Type of data
## Which analyses / Softwares - Workflow
### Genomic
1. Genome assembly using Canu
2. Correction using the BWA aligner (BWA-MEM) (reads trimming?)
3. contig scaffolding by gap spanning PCR and for one gap, SPAdes assembler with NinION 2D reads -> Complete assembly of plasmid.
4. Sequence coverage of chromosomal and plasmid
sequences determined with SAMtools (version 0.1.18)
5. SAMtools base-calling and assembly errors,
by aligning short reads to assembled contigs. A base was
corrected using the consensus of aligned reads.
6. The corrected sequences are annotated using Prokka (version
1.10) 
7. Maximum likelihood phylogenetic tree using ParSNP with data: the core genome of E. faecium E745 and an additional 72 E. faecium strains representing the global diversity of the species. Options: -c (forcing inclusion of all genome sequences) and -x (enabling recombination detection and filtering)
8. Visualization of tree using MEGA
9. Antibiotic resistance genes in the assembled
genome sequence of E. faecium E745 identified using
ResFinder.

### RNA-Seq
1. Data analysis was performed
using Rockhopper, using the default settings
for strand specific analysis.
2. Transcript levels, relative to _tuf_A, of the assayed
genes were calculated using REST 2009 V2.0.13. Housekeeping gene: _tuf_A

### Tn-Seq

## Time frame
## attention to checkpoints
## plan for long running times
## Data management plan

What is the aim of your project? What question(s) do you want to answer with your
research?

What type of analyses will you perform in order to answer these questions? And in
which order? Which softwares will you use? Are there any time bottlenecks? If so,
can you identify any analyses that will require longer times?

What is the time frame for your project? Can you define some time checkpoints for
when you should have finished certain analyses? When do you need to have finished
running all the softwares so you can start to analyze the data?

What types of data will you be handling? How much space do you need in order to
store those data? (You might not know that in advance, but pay attention to this as
you work and manage your available space!)

How will you organize your data? (see “Project Organization”)

# Analyses & Software
