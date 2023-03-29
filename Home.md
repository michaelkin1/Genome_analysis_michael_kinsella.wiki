# **Project - Michael Kinsella**
#### _RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum_ (Zhang _et al._ 2017)

<details>
<summary> Short Summary of Article:</summary>
Zhang et al. studies the genes involved in the growth of vancomycin-resistant Enterococcus faecium in order to find new potential targets for antimicrobial methods.  
E. faecium causes infections and with an increase in antibitoic resitance they pose a problem in modern healthcare. To study their growth Zhang et al. used RNA-sequencing and transposon sequencing. They used Illumina, Nanopore and Pacbio sequencing. They then grew the bacteria in human serum as well as brain heart infusion broth (BHI - a nutrient rich medium) and compared the expressions of genes between the serums. 
</details>


**Main Goal:** Determine genes important in growth of E. faecium in human serum. 

<details>

<summary>Project-plan:</summary>


### 1. Quality control (preprocessing)
#### FastQC
* **Function:** Quality control 
* **Data-type (input):** Raw Illumina reads (UPPMAX: genomics_data folder) 
* **Data-type (output):** HTML
* **Time:** 10 min


### 2. Preproccessing
#### Trimmomatic
* **Function:** Removes adapters and low quality bases, used for Illumina reads. 
* **Data-type (input):** Raw Illumina reads (UPPMAX: genomics_data folder)
* **Data-type (output):** FASTA
* **Time:** 1h 40min (50min per file, 2 files)
* **Note:** compare FastQC and Trimmomatic 

### 3. Assembly
#### Canu 
* **Function:**  Produces a contig, has processing within the software. 
* **Data-type:** Raw Pacbio and Nanopore reads (UPPMAX: genomics_data folder)
* **Data-type (output):** FASTA
* **Time:** 4,5h

#### Spades 
* **Function:** While using pacbio or nanopore as a reference - scaffolding
* **Data-type (input):** Trimmed Illumina reads 
* **Data-type (output):** FASTA
* **Time:** 2h

### 4. Quality control after assembly
#### FastQC
* **Function:** Quality control of assembly 
* **Data-type (input):** FASTQ (use for Canu and Spades separetely - make FASTA to FASTQ file)
* **Data-type (output):** HTML
* **Time:** 20min (2 files)

#### Quast 
* **Function:**  Compare assemblies for quality control 
* **Data-type (input):** FASTA (Genome assemblies from Canu and Spades)
* **Data-type (output):** HTML
* **Time:**  15min

#### MUMmerplot
* **Function:** Alignment for quality control
* **Data-type (input):** FASTA produced from Nucmer (Comparing the genome assembly Canu and Spades to each other as quality control) 
* **Data-type (output):** HTML
* **Time:** 5min

### 5. Annotation
#### Prokka 
* **Function:** Structural and functional annotation
* **Data-type (input):** FASTA (use the file from assembly with highest quality)
* **Data-type (output):** Various files
* **Time:** 

### 6. Synteny comparison 
#### MUMmerplot
* **Function:**  Alignment to check for synteny 
* **Data-type (input):** FASTA produced from Nucmer (Comparing the genome assembly from Canu or Spades depending which one has the best quality to the genome of E. durans (based of dendrogram in article by Lebreton _et al._ 2014) 
* **Data-type (output):** Images 
* **Time:** 5min

### 7. Alignment/Mapping
#### BWA
* **Function:** Maps sequences against annotated reference genome
* **Data-type (input):** FASTQ and FASTA (Converted from the highest quality assembly FASTA, FASTA from reference) 
* **Data-type (output):** SAM (will be converted to BAM using **SAMtools**)
* **Time:** ??
* **Note:** Here we compare the assembled genome to the RNA-seq and Tn-seq data (two different serums), and thereafter we can HTSeq to see what genes have a high expression in the different mediums. 

### 8. Expression analysis 
#### HTSeq
* **Function:**  Count reads (python package)
* **Data-type (input):** BAM and GFF (BAM from BWA, GFF from the BAM file using e.g., **Stringtie**)
* **Data-type (output):** txt file
* **Time:** 2-7h
* **Note:** can use for both Tn-seq and RNA-seq data

### 9. SNP-analysis 
#### BCFtools
* **Function:** analyze Single Nucleotide Polymorphisms (SNPs) - can show us if a SNP is more common i one population and if this is associated with differences in gene expression. 
* **Data-type (input):** Illumina reads and extra reads from McGann _et al._ (2016) 
* **Data-type (output):** various files
* **Time:** 1h 30min

</details>


<details>

<summary>Short Text Summary of the Project-plan:</summary>


First check quality of raw data with FastQC and trim the illumina reads with trimmomatic, and compare FastQC and trimmomatic. 
Then assemble the genomes with Spades and Canu, spades uses the illumina reads with PacBio or Nanopore reads as reference (scaffolding), while Canu uses the Nanopore and PacBio data to produce contigs (assembly). The assemblies will produce as FASTA file. 
Then evuluate this assembly with MUMmerplot, Quast and FastQC to determine which assembly has best quality. 
Then for synteny-analysis use MUMmerplot again with a reference from E. durans, and annotate the assembly with Prokka. 
Thereafter, using BWA we can align the genome-assembly to a RNA-seq and TN-seq for the different serums (which is important for the expression-analysis), which produces a SAM-file, which can be converted to a BAM-file via SAMtools. 
We can then study the expression levels via HTseq (python) using the BAM-file. 
BCFTools will also be used for SNP-analysis which can tell us if SNPs are responsible for differences in growth. 
</details>

<details>

<summary>Overview of Paper-specific Challenges and the Softwares that will be Used for These:</summary>

![image](https://user-images.githubusercontent.com/128709384/228542077-c509faed-ab98-4f0e-8552-d1fa9d27eb9d.png)

</details>

<details>
<summary>References:</summary>
Lebreton F, Willems RJL, Gilmore MS. 2014. Enterococcus Diversity, Origins in Nature, and Gut Colonization. Enterococci: From Commensals to Leading Causes of Drug Resistant Infection 

McGann P, Bunin JL, Snesrud E, Singh S, Maybank R, Ong AC, Kwak YI, Seronello S, Clifford RJ, Hinkle M, Yamada S, Barnhill J, Lesho E. 2016. Real time application of whole genome sequencing for outbreak investigation – What is an achievable turnaround time? Diagnostic Microbiology and Infectious Disease 85: 277–282.

</details>
