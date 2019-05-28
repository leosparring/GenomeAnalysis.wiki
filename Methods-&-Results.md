# Introduction
This page includes documentation for how each step of the analysis was performed. The results, and some answers to the questions of the lab manual.

# Genome Analysis

## Genome assembly using Canu and Pacbio data.
Pacbio in 7 files.
```
m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1.subreads.fastq.gz
m131023_233432_42174_c100519312550000001823081209281335_s1_X0.2.subreads.fastq.gz
m131023_233432_42174_c100519312550000001823081209281335_s1_X0.3.subreads.fastq.gz
m131024_200535_42174_c100563672550000001823084212221342_s1_p0.1.subreads.fastq.gz
m131024_200535_42174_c100563672550000001823084212221342_s1_p0.2.subreads.fastq.gz
m131024_200535_42174_c100563672550000001823084212221342_s1_p0.3.subreads.fastq.gz
```

Canu requires an expected genome size. This was obtained from the following article:

Qin, X., Galloway-Peña, J. R., Sillanpaa, J., Roh, J. H., Nallapareddy, S. R., Chowdhury, S., … Murray, B. E. (2012). Complete genome sequence of Enterococcus faecium strain TX16 and comparative genomic analysis of Enterococcus faecium genomes. BMC microbiology, 12, 135. doi:10.1186/1471-2180-12-135

Primary assembly was performed with script: 190404_canu_pacbio_assembly.sh

Command:
```
canu -p 190404_pacbio_assembly genomeSize=3.1m -d /home/lesp0343/GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190404_genome_assembly_pacbio -pacbio-raw /home/lesp0343/GenomeAnalysis/genome_analysis/data/raw_data/genomics_data/pacbio/*.fastq.gz
```

## Assembly improvement with genomic Illumina data
Due to the high error rate in Pacbio data, short reads of high quality can be mapped to the assembly, and the erroneous bases can be replaced.

This was performed with the forward file:
```
E745-1.L500_SZAXPI015146-56_1_clean.fq.gz
```
and the reverse file:
```
E745-1.L500_SZAXPI015146-56_2_clean.fq.gz
```
## Quality control of genomic data using FastQC
Created metadata files:
```
190404_E745-1.L500_SZAXPI015146-56_1_clean_fastqc.zip
190404_E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html
190404_E745-1.L500_SZAXPI015146-56_2_clean_fastqc.zip
190404_E745-1.L500_SZAXPI015146-56_2_clean_fastqc.html
```

All of the reads were above Q28

However, there was a weak warning about overrepresented KMERs for the second file. These files had already been trimmed. They were deemed OK to be used for assembly improvement

### Correction of draft assembly using BWA mem

The bwa alignment was run with the commands:
```
bwa index /home/lesp0343/GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190404_genome_assembly_pacbio/190404_pacbio_assembly.contigs.fasta
```

```
bwa mem -M -t 2 /home/lesp0343/GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190404_genome_assembly_pacbio/190404_pacbio_assembly.contigs.fasta /home/lesp0343/GenomeAnalysis/genome_analysis/data/raw_data/genomics_data/illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz /home/lesp0343/GenomeAnalysis/genome_analysis/data/raw_data/genomics_data/illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz > 190405_bwa_illumina_correction_aln_1.sam
```

### Sam file to bam file using samtools

Samtools was used with the command
```
samtools view -Sb  190405_bwa_illumina_correction_aln_1.sam  >  190405_bwa_illumina_correction_aln_1.bam
```
sorting using:
```
samtools sort 190405_bwa_illumina_correction_aln_1.bam -o 190405_bwa_illumina_correction_aln_1.sorted.bam
```
Indexing using:
```
samtools index GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190405_genome_correction_illumina/190405_bwa_illumina_correction_aln_1.sorted.bam
```
### Pilon assembly improvement

Pilon performs the actual assembly improvement. It was run using the following command:
```
pilon --genome /home/lesp0343/GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190404_genome_assembly_pacbio/190404_pacbio_assembly.contigs.fasta --bam GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190405_genome_correction_illumina/190405_bwa_illumina_correction_aln_1.sorted.bam --output 190405_pilon_illumina_to_pacbio
```

## Visualization of genome assembly with IGV

Commands:
```
module load java
module load bioinfo-tools
module load IGV
igv-node
```

![](https://github.com/leosparring/GenomeAnalysis/blob/master/genome_analysis/figures/190405_IGV_illumina_to_pacbio.png?raw=true)

In this image, the mapped Illumina reads are visualized against the genome assembly.

## Assembly of Nanopore and Illumina data using Spades

Using spades, it is possible to construct a genome assembly in a single command. This will be done with both Illumina and Nanopore data.

This was performed with the following command: 

```
spades.py -t 2 --nanopore ~/GenomeAnalysis/genome_analysis/data/raw_data/genomics_data/nanopore/E745_all.fasta.gz -1 ~/GenomeAnalysis/genome_analysis/data/raw_data/genomics_data/illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz -2 ~/GenomeAnalysis/genome_analysis/data/raw_data/genomics_data/illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz -o ~/GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190405_spades_assembly
```

## Assembly evaluation using Quast
In order to decide which of the two assemblies to continue with, both of them were evaluated using Quast. 

Downloaded the genome assembled by the authors of the paper using
[lesp0343@r333 190411_complete_assembly_paper]$ wget -O CP014529.1.fasta 'https://www.ncbi.nlm.nih.gov/search/api/sequence/CP014529.1/?report=fasta'

This is split into 7 files, containing the whole genome sequence in one, and the 6 plasmids in others. This was made into a single multifasta file by the following commands:

```
cat CP*.fasta > myfile.txt

awk '/^>/ {printf("\n%s\n",$0);next; } { printf("%s",$0);}  END {printf("\n");}' < myfile.txt > multifasta.txt
```
### Quast with the corrected pacbio assembly
Ran Quast against the authors' assembly using the command:

```
python /sw/apps/bioinfo/quast/4.5.4/rackham/bin/quast.py /home/lesp0343/GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190405_genome_correction_illumina/190405_pilon_illumina_to_pacbio.fasta /home/lesp0343/GenomeAnalysis/genome_analysis/data/raw_data/190411_complete_assembly_paper/multifasta.faa 
```

Pacbio assembly compared against the authors' assembly: [Assembly report](http://htmlpreview.github.io/?https://github.com/leosparring/GenomeAnalysis/blob/master/genome_analysis/analyses/02_genome_assembly/190411_quast_pilon_vs_paper/icarus_viewers/alignment_viewer.html)

Pacbio dotplot: [Mummerplot](http://htmlpreview.github.io/?https://github.com/leosparring/GenomeAnalysis/blob/master/genome_analysis/analyses/02_genome_assembly/190411_quast_pilon_vs_paper/contigs_reports/190405_pilon_illumina_to_pacbio_mummerplot.html)

Nanopore assembly compared against the authors' assembly: [Icarus.html](http://htmlpreview.github.io/?https://github.com/leosparring/GenomeAnalysis/blob/master/genome_analysis/analyses/02_genome_assembly/190411_quast_nanopore_vs_paper/icarus.html)

Nanopore dotplot: [Mummerplot](http://htmlpreview.github.io/?https://github.com/leosparring/GenomeAnalysis/blob/master/genome_analysis/analyses/02_genome_assembly/190411_quast_nanopore_vs_paper/contigs_reports/contigs_mummerplot.html)

Due to the lower contig number of the Pacbio assembly, the subsequent analyses were performed using this assembly.

## Structural and Functional Annotation

Prokka can rapidly perform both structural and functional annotation of prokaryotic genomes.



## Synteny comparison with a closely related genome

Eenterococcus casseliflavus was used for synteny comparison

scp copy with

scp GCF_000157355.2_ASM15735v2_genomic.gff.gz lesp0343@rackham.uppmax.uu.se:/home/lesp0343/GenomeAnalysis/




## Synteny comparison with the annotated genome

Reference genome downloaded from ncbi. accession: GCF_000174395.2_ASM17439v2

Made a database of my assembled genome.

makeblastdb -in Genome1 -dbtype nucl

Ran blast, corrected genome vs ncbi genome fasta sequences.

[lesp0343@rackham2 190405_genome_correction_illumina]blastn -query /home/lesp0343/GenomeAnalysis/genome_analysis/data/raw_data/190411_reference_genome/GCF_000174395.2_ASM17439v2/GCF_000174395.2_ASM17439v2_genomic.fna -db 190405_pilon_illumina_to_pacbio.fasta -evalue 1 -task megablast -outfmt 6 > 190425_pilonCorrection_vs_ncbiGenome.crunch

Then opened ACT with the comparison file 190425_pilonCorrection_vs_ncbiGenome.crunch
and the fna file from ncbi and the gff file of my Prokka annotation

## Trimming with transcriptomic reads
Performed using trimmomatic and the following command:

```
trimmomatic PE /home/lesp0343/GenomeAnalysis/genome_analysis/data/raw_data/transcriptomics_data/RNA-Seq_Serum/untrimmed/ERR1797969_pass_1.fastq.gz /home/lesp0343/GenomeAnalysis/genome_analysis/data/raw_data/transcriptomics_data/RNA-Seq_Serum/untrimmed/ERR1797969_pass_2.fastq.gz ERR1797969_forward_paired.fq.gz ERR1797969_forward_unpaired.fq.gz ERR1797969_reverse_paired.fq.gz ERR1797969_reverse_unpaired.fq.gz ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:25 MINLEN:36
```

This will remove the first and last 3 bases. The sliding window will calculate the average quality over 4 bases and slide to the end of the read. If the quality is below a phred-score of 25, the read of subsequent bases will be stripped and only the preceding bases will be kept.

Assessment of the trimmed reads was performed with FastQC. This revealed 

...


RNA mapping was performed with the already trimmed reads.

## RNA mapping with BWA

RNA mapping of transcriptomic reads was performed only with reads that reached the quality threshold both in the forward and the reverse files.

Transcriptomic mapping was performed similarly to the previous method of genomic mapping (Illumina reads).

```
bwa index /home/lesp0343/GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190405_genome_correction_illumina/190405_pilon_illumina_to_pacbio.fasta

bwa mem -M -t 2 /home/lesp0343/GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190405_genome_correction_illumina/190405_pilon_illumina_to_pacbio.fasta /home/lesp0343/GenomeAnalysis/genome_analysis/data/raw_data/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797972_pass_1.fastq.gz /home/lesp0343/GenomeAnalysis/genome_analysis/data/raw_data/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797972_pass_2.fastq.gz > 190425_bwa_ERR1797972_pass_BH_sample1.sa

samtools view -Sb 190425_bwa_ERR1797972_pass_BH_sample1.sam > 190425_bwa_ERR1797972_pass_BH_sample1.bam

# rm 190425_bwa_ERR1797972_pass_BH_sample1.sam
```
and similarly for all serum and BH files.

## Gene counting

Gene counting was performed with HTSeq by using the .gff file outputted from Prokka.

The following command gave an error:

```
htseq-count /home/lesp0343/GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190411_prokka_annotation_pilon/PROKKA_04112019.gff /home/lesp0343/GenomeAnalysis/genome_analysis/analyses/190425_RNA_mapping/190425_bwa_ERR1797972_pass_BH_sort_sample1.bam /home/lesp0343/GenomeAnalysis/genome_analysis/analyses/190425_RNA_mapping/190506_bwa_ERR1797969_serum_sort_sample1.bam --order=pos --format=bam
```
The error was caused by HTSeq not being able to interpret the .gff file. 

Using the script 190507_GBKtoGTF.py, the gbk file, also outputted by Prokka, could be converted into gtf. Using this the following HTSeq command did work:

```
htseq-count /home/lesp0343/GenomeAnalysis/genome_analysis/analyses/190425_RNA_mapping/190503_bwa_ERR1797974_BH_sort_sample3.bam /home/lesp0343/GenomeAnalysis/genome_analysis/analyses/02_genome_assembly/190411_prokka_annotation_pilon/PROKKA_04112019.gtf --type=CDS --format=bam > 190503_bwa_ERR1797974_BH_sort_sample3.csv
```

## Differential Expression Analysis

The differential expression analysis was performed locally with R and DESeq2.

The R code was

---
title: "Differential Expression Analysis"
author: "Leonard Sparring"
date: "5/21/2019"
output:
  html_document:
    df_print: paged
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
library(DESeq2)
```



```{r, include=TRUE}

sampleCondition <- c('BH','BH','BH','Serum','Serum','Serum')

sampleFiles <- grep("csv",list.files("/home/leo/Documents/GenomeAnalysis/GenomeAnalysis/genome_analysis/analyses/190516_htseq_count_data/"),value=TRUE)

sampleTable <- data.frame(sampleName = c('BH_1','BH_2','BH_3','Serum_1','Serum_2','Serum_3'),
                          fileName = sampleFiles,
                          condition = sampleCondition)

ddsHTSeq <- DESeqDataSetFromHTSeqCount(sampleTable = sampleTable,
                                       directory = "/home/leo/Documents/GenomeAnalysis/GenomeAnalysis/genome_analysis/analyses/190516_htseq_count_data",
                                       design= ~ condition)
ddsHTSeq

```

```{r, include=TRUE}
# Filtering out the hypothetical proteins
#mykeep <- !grepl("KAEIAEFF*", rownames(counts(ddsHTSeq)))
#names(mykeep) <- rownames(counts(ddsHTSeq))
#nrow(ddsHTSeq)
#ddsHTSeq <- ddsHTSeq[mykeep,]
#nrow(ddsHTSeq)
#counts(ddsHTSeq)

#Pre-filtering
keep <- rowSums(counts(ddsHTSeq)) >= 10
ddsHTSeq <- ddsHTSeq[keep,]
counts(ddsHTSeq)
nrow(ddsHTSeq)


```
```{r, include=TRUE}

# Differential expression analysis

ddsHTSeq <- DESeq(ddsHTSeq)
res <- results(ddsHTSeq)
res
```

```{r, include=TRUE}
# Ordered genes by log2foldchanges

resOrdered <- res[order(res$log2FoldChange),]

summary(res)
res05 <- results(ddsHTSeq, alpha=0.05)
summary(res05)


sum(res$padj < 0.1, na.rm=TRUE) # Way too many?




```

```{r, include=TRUE}

# Exporting most significant genes to csv

resSig <- subset(resOrdered, padj < 0.01)
resSig

write.csv(as.data.frame(resSig), 
          file="condition_Serum_vs_BH.csv")

write.csv(as.data.frame(resSig[ order( -resSig$log2FoldChange, -resSig$baseMean ),]), file="UpRegulated.csv")

```


```{r, include=TRUE}
# Log fold change shrinkage for visualization and ranking

resultsNames(ddsHTSeq)

resLFC <- lfcShrink(ddsHTSeq, coef="condition_Serum_vs_BH", type="apeglm")
resLFC

```

```{r, include=TRUE}

# Plot of shrunken log2 fold changes
plotMA(resLFC, ylim=c(-2,2))

```

# Heatmap of downregulated differentially expressed genes. normalized counts ordered by most differentially log fold changes

```{r, include=TRUE}

library("pheatmap")

ntd <- normTransform(ddsHTSeq)

select <- order(rowMeans(counts(ddsHTSeq,normalized=TRUE)),
                decreasing=TRUE)

rowMeansCounts <- assay(ntd)[select,]
topVarGenes <- subset(rowMeansCounts, rownames(rowMeansCounts) %in% row.names(resOrdered)[1:20])


df <- as.data.frame(colData(ddsHTSeq)[,c("condition","sizeFactor")])
pheatmap(topVarGenes, cluster_rows=FALSE, show_rownames=TRUE,
         cluster_cols=FALSE, annotation_col=df)

```

# DE of upregulated genes

```{r, include=TRUE}


select <- order(rowMeans(counts(ddsHTSeq,normalized=TRUE)),
                decreasing=TRUE)

resNegOrdered <- res[order(-res$log2FoldChange),]

rowMeansCounts <- assay(ntd)[select,]
topVarNegGenes <- subset(rowMeansCounts, rownames(rowMeansCounts) %in% row.names(resNegOrdered)[1:20])


df2 <- as.data.frame(colData(ddsHTSeq)[,c("condition","sizeFactor")])
pheatmap(topVarNegGenes, cluster_rows=FALSE, show_rownames=TRUE,
         cluster_cols=FALSE, annotation_col=df2)





```


# Ordered by p-value

```{r, include=TRUE}


select <- order(rowMeans(counts(ddsHTSeq,normalized=TRUE)),
                decreasing=TRUE)

resPvalOrdered <- res[order(res$pvalue),]

rowMeansCounts <- assay(ntd)[select,]
topVarPvalGenes <- subset(rowMeansCounts, rownames(rowMeansCounts) %in% row.names(resPvalOrdered)[1:20])


df3 <- as.data.frame(colData(ddsHTSeq)[,c("condition","sizeFactor")])
pheatmap(topVarPvalGenes, cluster_rows=FALSE, show_rownames=TRUE,
         cluster_cols=FALSE, annotation_col=df3)




```








