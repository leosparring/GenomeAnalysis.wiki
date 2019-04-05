# Introduction
This page includes documentation for how each step of the analysis was performed.

# Genome Analysis

**2019-04-04**
## Data for canu
Pacbio in 7 files.
m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1.subreads.fastq.gz
m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1.subreads.fastq.gz.save
m131023_233432_42174_c100519312550000001823081209281335_s1_X0.2.subreads.fastq.gz
m131023_233432_42174_c100519312550000001823081209281335_s1_X0.3.subreads.fastq.gz
m131024_200535_42174_c100563672550000001823084212221342_s1_p0.1.subreads.fastq.gz
m131024_200535_42174_c100563672550000001823084212221342_s1_p0.2.subreads.fastq.gz
m131024_200535_42174_c100563672550000001823084212221342_s1_p0.3.subreads.fastq.gz

Ran the analysis without the save file.

## Canu
genome size taken from
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3433357/

Primary assembly was performed with script: 190404_canu_pacbio_assembly.sh

Output was placed in 
/home/lesp0343/GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190404_genome_assembly_pacbio
with prefix filename: 190404_pacbio_assembly

## Data for Illumina
E745-1.L500_SZAXPI015146-56_1_clean.fq.gz
E745-1.L500_SZAXPI015146-56_2_clean.fq.gz

## Quality control of genomic data using FastQC
Created metadata files:
190404_E745-1.L500_SZAXPI015146-56_1_clean_fastqc.zip
190404_E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html
190404_E745-1.L500_SZAXPI015146-56_2_clean_fastqc.zip
190404_E745-1.L500_SZAXPI015146-56_2_clean_fastqc.html

All of the reads were above Q28
However, there was a weak warning about overrepresented KMERs for the second file.

**2019-04-05**
## Correction of draft assembly using BWA mem, samtools and Pilon

The bwa alignment was run with the commands:

bwa index /home/lesp0343/GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190404_genome_assembly_pacbio/190404_pacbio_assembly.contigs.fasta

bwa mem -M -t 2 /home/lesp0343/GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190404_genome_assembly_pacbio/190404_pacbio_assembly.contigs.fasta /home/lesp0343/GenomeAnalysis/genome_analysis/data/raw_data/genomics_data/illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz /home/lesp0343/GenomeAnalysis/genome_analysis/data/raw_data/genomics_data/illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz > 190405_bwa_illumina_correction_aln_1.sam

The output file was placed in
GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190405_genome_correction_illumina/

Samtools was used with the command
samtools view -Sb  190405_bwa_illumina_correction_aln_1.sam  >  190405_bwa_illumina_correction_aln_1.bam





## Assembly evaluation using Quast, MuMmerplot, BCFtools



## Alignment of Illumina reads with BWA

## Assembly improvement with Pilon and SAMtools

## Samtools

## Annotation using Prokka





