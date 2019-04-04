# Introduction
This page includes documentation for how each step of the analysis was performed.

# Genome Analysis

**2019-04-04**
## Data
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

output placed in 
/home/lesp0343/GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190404_genome_assembly_pacbio
with filename: 190404_pacbio_assembly




