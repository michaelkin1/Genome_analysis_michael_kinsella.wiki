# RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum

## Aims of analysis
Enterococcus faecium is a type of bacteria commonly found in the human digestive system. It can also cause serious bloodstream infections in people who are hospitalized. In the study done by Zhang et al. (2017), they aim to identify specific genes that play a role in the growth of E. faecium in human blood, since previous to their study we don't fully understand how E. faecium is able to survive and grow in the blood during an infection. To delve into this, they analyzed the bacterial RNA (transcriptome) using RNA sequencing (RNA-seq). By examining the gene expression patterns, they hoped to gain insights into the mechanisms that enable E. faecium to thrive in the bloodstream during an infection (Zhang et al. 2017). 

I will be attempting to replicate some of the data-analysis performed in Zhang and his/her colleagues study. 

Below is a summary of the methods and softwares used in trying to replicate Zhang and his colleagues study. 

## 1. Trimming - Trimmomatic

### Discussion: 
We do trimmomatic on the Illumina reads to remove the adapaters from both the forwards and reverse reads. 

## 2. Assembly - Canu & Spades
### Discussion: 
After trimmomatic (and FastQC) we do two different assemblies; Canu and Spades. Canu uses long reads (Pacbio and Nanopore) while Spades uses short reads (Illumina) and Nanopore as reference for scaffolding. Canu also has an trimming step built into the algorithm which means we don't (neccesailry) need to do any clean up with the long reads as we do with the Illumina reads, since Spades doesn't have the same trimming step. By doing two assemblies I can then evuluate the two assemblies and compare them to see whcih assembly produces the best result and use that one for downstream analysis. 

## 3. Quality Control (Pre & Post trimming/Assembly) - MUMmerplot, BLAST, Quast, FastQC
### FASTQC: 
### Results:
**Pre-trimmomatic (forward):**

<img width="479" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/ad89a32f-4e5f-436e-86e7-7ee7482c819c">

**Pre-trimmomatic (reverse):**

<img width="483" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/4f4b7525-6a64-4205-877c-25dca2cb6282">

**Post-trimmomatic (forward):**

<img width="483" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/5c77c3e4-e34e-4441-9885-87928031d48b">

**Post-trimmomatic (reverse):**

<img width="477" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/7788aca0-b4b7-455d-85a3-4f4831141436">

### PROKKA

<img width="458" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/4c51e7d8-c1eb-41ca-8f3a-b73f3f6e67be">

### MUMmerplot

<img width="401" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/479c3df8-5c47-46b5-908c-02244dbb416b">


### BLASTn

<img width="849" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/cfc65613-865e-4b0b-bc60-58b43a72a9a6">

**FASTQC:**

Here we can see four plots of forward and reverse Illumina reads, before and after using trimmomatic. Both reads show high quality (green area), even though the reverse reads have a high standard deviation. Furthermore, we can see virtually no difference between the pre- and post trimmomatic data, suggesting that the raw Illumina reads data was already trimmed. 

**PROKKA:**

Here's a table from the Prokka evulation of the Spades and Canu assemblies. There are mutiple variables we can look at for evaluating quality such as mismatches, misasemblies, N50, etc., but here we mostly care about number of contigs and total length, in which Canu has fewer contigs and a larger total length. Therefore I choose Canu for downstream analysis.

**MUMmerplot:** 

Here we can see that the Canu assembly maps to the entire reference genome, due to the long red and blue lines covering the whole span.

**BLASTn:** 

Here compare the nucleotide sequence of the Canu assembly to the reference genome of the organism of interest, Enteroccocus Faecium. We can see here, similarily to MUMmerplot, that the Canu assembly (bottom of figure) covers/maps to almost all of the reference genome (top of figure), which is a good sign of a good assembly. 

## 4. Annotation - Prokka
Prokka is primarily designed for prokaryotes and provides a functional annotation of the Canu assembly. Genus and kingdom is specified for E. faecium to aid the annotation. 

## 5. Mapping & Counting Reads - BWA & HTSeq

BWA (Burrow Wheeler Alignment) is used to map the reads of the RNA-seq data, meaning it matches the RNA-seq to the refertence genome, which in this case is the Canu-assembly. The RNA-seq data is divided into two different mediums of which E. faecium is grown, Human serum and BH-broth, in which each medium has three samples, resulting in six different RNA-seq files being analyzed. 

Within the BWA-script, first indexing is done to create a data structure from the reference genome that allows quick retrieval of sequence information. After this the BWA-mapping is done (MEM-method), then SAMtools is used to sort the alignment reads of the BWA-mapping, which is also indexed. 

After the BWA-mapping and SAMtools sorting, HTSeq is used to count the number of reads which is mapped/aligned to each gene. 

## 6. Differential Expression Analysis - DESeq2 (Rstudio)

Lastly DESeq2, which is a package in R, is used to analyze the differential expression of the genes between the the two mediums (Human serum and BH) in E. faecium. 


**Graph showing the the change in expression between the two mediums and the amount of counts for each gene:**

<img width="940" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/dd07e4a5-9c7b-4e1d-a8d2-e2f470760dc3">


**Heatmap of the top 20 genes with largest difference in expression netween the different samples in the two enviroments (BH and human serum):**

<img width="951" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/bfb011a9-e024-410d-ab69-fa34fe4297cf">


**Number of up and down regulated genes & number of signifant differentiealy expressed genes (alpha=0.01):**

<img width="255" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/adc0ac6c-48e2-45ee-b28a-ef74245b6044">

References: 
Zhang X, de Maat V, Guzmán Prieto AM, Prajsnar TK, Bayjanov JR, de Been M, Rogers MRC, Bonten MJM, Mesnage S, Willems RJL, van Schaik W. 2017. RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. BMC genomics 18: 893.


