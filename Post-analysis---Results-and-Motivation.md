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

Here we can see that the 

**BLASTn:** 

Here compare the nucleotide sequence of the Canu assembly to the reference genome of the organism of interest, Enteroccocus Faecium. We can see here, similarily to MUMmerplot, that the Canu assembly (bottom of figure) covers/maps to almost all of the reference genome (top of figure), which is a good sign of a good assembly. 

## 4. Annotation - Prokka
Prokka is primarily designed for prokaryotes and provides a functional annotation of the Canu assembly. Genus and kingdom is specified for E. faecium to aid the annotation. 

## 5. Mapping & Counting Reads - BWA & HTSeq

## 6. Differential Expression Analysis - DESeq2 (Rstudio)

### Log fold change plot
<img width="944" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/3a267cb2-65a8-4885-8ecc-a73debffa7de">


<img width="936" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/96be1b6d-7fe5-42d7-b273-2943458b5eb1">


### Significant differentially expressed genes (alpha = 0.05):
<img width="475" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/93c89003-4dcb-4dbe-8859-23a45a949ac0">

### Significant differentially expressed genes (alpha = 0.01):

<img width="472" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/c65e3b36-219b-448b-9386-832144c0af05">



<img width="470" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/cd1b3a28-0166-4cd1-952f-a382f1bba25a">


