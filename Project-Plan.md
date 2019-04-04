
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

# Overview
This project is working on the data of Zhang _et al._ from the paper "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum".

## Goals
The purpose of this study is to determine fitness of vancomycin-resistant enterococcus faecium. In order to do this, the genome has to be assembled, the RNA-expression level has to be quantified of the resistant genes and the transposon screening library will be analyzed. 

## Type of sample
The species is Enterococcus faecium. It is commensal of the human GI-tract and a common cause of sepsis. It is still unknown how the bacteria can survive and grow in blood. During an outbreak of vancomycin resistant enterococcus infections, E. faecium of strain E745 was obtained by rectal swab. 

## Type of data
### Genomic data
* Illumina
* Nanopore
* PacBio

### Transcriptomic data
* RNA-Seq from bacteria grown in serum
* RNA-Seq from bacteria grown in brain heart infusion broth
* Tn-Seq from bacteria grown in serum
* Tn-Seq from bacteria grown in human serum
* Tn-Seq from bacteria in brain heart infusion broth

# Analyses & Software
### Genomic data
* Trimmomatic - For reads preprocessing
* Canu - For primary assembly.
* Spades - For combining long and short reads.

### RNA-Seq
* Trinity - For RNA Assembly (not for paper 1 in the lab manual???)
* Quast - Assembly evaluation
* MUMmerplot - Assembly evaluation
* BCFtools - Assembly evaluation (takes more than 15 min, ca 1.5 h)
* Prokka - Genome annotation
* BWA - To align RNA reads.
* Htseq - Differential expression
* Deseq2(R) - Differential expression 

# Time Frame
## Checkpoints
Here is listed a plan for when each step of the project should be done.

* Genome assembly with PacBio reads.
* Assembly evaluation.
* Structural and functional annotation.
* Synteny comparison with a closely related genome.
* Reads preprocessing: trimming + quality check (before and after)
* RNA-Seq reads alignment against assembled genome.
* Differential expression analysis between rich medium and heat-inactivated serum
conditions.
Extra analyses:
* Genome assembly with Illumina and Nanopore reads.
* Assembly evaluation (extra methods).
* Plasmid identification.
* SNPs calling.
* Evaluate antibiotic resistance potential.
* Identify essential genes for growth in human serum based on the Tn-Seq data

## Long run-times
## Workflow
### Genomic
0. Reads trimming using trimmomatic (?) - 50 min runtime
1. Genome assembly using Canu - 4.5 h
2. Correction using the BWA aligner (BWA-MEM)
3. Contig scaffolding by gap spanning PCR and for one gap, SPAdes assembler with NinION 2D reads -> Complete assembly of plasmid - 2 h runtime
4. Assembly validation. Sequence coverage of chromosomal and plasmid
sequences determined with (SAMtools(?), BCFtools 90 min, MUMmerplot, Quast 15 min,
5. SAMtools base-calling and assembly errors(?),
by aligning short reads to assembled contigs. A base was
corrected using the consensus of aligned reads.
55. RNA assembly using trinity.
6. The corrected sequences are annotated using Prokka (version
1.10)
**Done before 2019-04-12**

**Possible steps**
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

# Data Management Plan

Tree structure:
.
├── bin
├── folder_structure.txt
├── GenomeAnalysis
│   ├── genome_analysis
│   │   ├── analyses
│   │   │   ├── 01_preprocessing
│   │   │   │   └── readme.txt
│   │   │   ├── 02_genome_assembly
│   │   │   │   └── readme.txt
│   │   │   └── 03_structural_annotation
│   │   │       └── readme.txt
│   │   ├── code
│   │   │   └── readme.txt
│   │   └── data
│   │       ├── metadata
│   │       │   └── readme.txt
│   │       ├── raw_data
│   │       │   ├── genomics_data
│   │       │   │   ├── illumina
│   │       │   │   │   ├── E745-1.L500_SZAXPI015146-56_1_clean.fq.gz -> /proj/g2019003/nobackup/private/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz
│   │       │   │   │   └── E745-1.L500_SZAXPI015146-56_2_clean.fq.gz -> /proj/g2019003/nobackup/private/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz
│   │       │   │   ├── nanopore
│   │       │   │   │   └── E745_all.fasta.gz -> /proj/g2019003/nobackup/private/1_Zhang_2017/genomics_data/Nanopore/E745_all.fasta.gz
│   │       │   │   └── pacbio
│   │       │   │       ├── m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1.subreads.fastq.gz -> /proj/g2019003/nobackup/private/1_Zhang_2017/genomics_data/PacBio/m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1.subreads.fastq.gz
│   │       │   │       ├── m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1.subreads.fastq.gz.save -> /proj/g2019003/nobackup/private/1_Zhang_2017/genomics_data/PacBio/m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1.subreads.fastq.gz.save
│   │       │   │       ├── m131023_233432_42174_c100519312550000001823081209281335_s1_X0.2.subreads.fastq.gz -> /proj/g2019003/nobackup/private/1_Zhang_2017/genomics_data/PacBio/m131023_233432_42174_c100519312550000001823081209281335_s1_X0.2.subreads.fastq.gz
│   │       │   │       ├── m131023_233432_42174_c100519312550000001823081209281335_s1_X0.3.subreads.fastq.gz -> /proj/g2019003/nobackup/private/1_Zhang_2017/genomics_data/PacBio/m131023_233432_42174_c100519312550000001823081209281335_s1_X0.3.subreads.fastq.gz
│   │       │   │       ├── m131024_200535_42174_c100563672550000001823084212221342_s1_p0.1.subreads.fastq.gz -> /proj/g2019003/nobackup/private/1_Zhang_2017/genomics_data/PacBio/m131024_200535_42174_c100563672550000001823084212221342_s1_p0.1.subreads.fastq.gz
│   │       │   │       ├── m131024_200535_42174_c100563672550000001823084212221342_s1_p0.2.subreads.fastq.gz -> /proj/g2019003/nobackup/private/1_Zhang_2017/genomics_data/PacBio/m131024_200535_42174_c100563672550000001823084212221342_s1_p0.2.subreads.fastq.gz
│   │       │   │       └── m131024_200535_42174_c100563672550000001823084212221342_s1_p0.3.subreads.fastq.gz -> /proj/g2019003/nobackup/private/1_Zhang_2017/genomics_data/PacBio/m131024_200535_42174_c100563672550000001823084212221342_s1_p0.3.subreads.fastq.gz
│   │       │   ├── readme.txt
│   │       │   └── transcriptomics_data
│   │       │       ├── RNA-Seq_BH -> /proj/g2019003/nobackup/private/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH
│   │       │       ├── RNA-Seq_Serum -> /proj/g2019003/nobackup/private/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum
│   │       │       ├── Tn-Seq_BHI -> /proj/g2019003/nobackup/private/1_Zhang_2017/transcriptomics_data/Tn-Seq_BHI
│   │       │       ├── Tn-Seq_HSerum -> /proj/g2019003/nobackup/private/1_Zhang_2017/transcriptomics_data/Tn-Seq_HSerum
│   │       │       └── Tn-Seq_Serum -> /proj/g2019003/nobackup/private/1_Zhang_2017/transcriptomics_data/Tn-Seq_Serum
│   │       └── trimmed_data
│   │           └── readme.txt
│   └── README.md
├── glob
│   └── private
└── private

25 directories, 19 files

