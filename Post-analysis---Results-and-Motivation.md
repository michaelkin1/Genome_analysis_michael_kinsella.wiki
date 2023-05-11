## 1. Trimming - Trimmomatic

### Discussion: 
We do trimmomatic on the Illumina reads to remove the adapaters from both the forwards and reverse reads. 

## 2. Assembly - Canu & Spades
### Discussion: 
After trimmomatic (and FastQC) we do two different assemblies; Canu and Spades. They differ slightly 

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

### Discussion:



## 4. Annotation - Prokka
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


