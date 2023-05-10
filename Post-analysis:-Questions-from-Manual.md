## 1. Trimming - Trimmomatic 

Q: How many reads have been discarded after trimming?

Q: How can this affect your future analyses and results?

Q: How is the quality of your data after trimming?

Q: What do the LEADING, TRAILING and SLIDINGWINDOW options do?


## 2. Assembly - Canu & Spades

Q: What information can you get from the plots and reports given by the assembler (if
you get any)?

Q: What intermediate steps generate informative output about the assembly?

Q: How many contigs do you expect? How many do you obtain?

Q: What is the difference between a ‘contig’ and a ‘unitig’?

Q: What is the difference between a ‘contig’ and a ‘scaffold’?

Q: What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?

Q: Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?

Q: How different do different assemblers perform for the same data?

Q: Can you see any other letter apart from AGTC in your assembly? If so, what are
those?

## 3. Quality Control (Pre & Post trimming/Assembly) - MUMmerplot, BLAST, Quast, FastQC

### 
### FastQC: 
Q: What is the structure of a FASTQ file?

Q: How is the quality of the data stored in the FASTQ files? How are paired reads
identified?

Q: How is the quality of your data?

Q: What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?

### MUMmerplot & Quast:
Q: What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

Q: How does your assembly compare with the reference assembly? What can have
caused the differences?

Q: Why do you think your assembly is better/worse than the public one?

Q: When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?

### BLASTn 
Q: How relevant is the output format that you choose?

Q: How do the resulting hits vary when you change the minimum e-value?

Q: How is the alignment score calculated?

Q: How important is the number of threads when you blast against a database, or
against a particular sequence?

## 4. Annotation - Prokka


Q: What types of features are detected by the software? Which ones are more reliable
a priori?

Q: How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?

Q: Why is it more difficult to do the functional annotation in eukaryotic genomes?

Q: How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?

Q: How can you evaluate the quality of the obtained functional annotation?

Q: How comparable are the results obtained from two different structural annotation
softwares?

## 5. Mapping & Counting Reads - BWA & HTSeq

### BWA: 

Q: What percentage of your reads map back to your contigs? Why do you think that
is?

Q: What potential issues can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?

Q: What percentage of reads map to genes?

Q: How many reads do not map to genes? What does that mean? How does that
relate to the type of sequencing data you are mapping?

Q: What do you interpret from your read coverage differences across the genome?

Q: Do you see big differences between replicates?

### HTSeq: 
Q: What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed?

Q: In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data only
from the read counts?

## 6. Differential Expression Analysis - DESeq2 (Rstudio)

Q: If your expression results differ from those in the published article, why could it be?

Q: How do the different samples and replicates cluster together?

Q: What effect and implications has the p-value selection in the expression results?

Q: What is the q-value and how does it differ from the p-value? Which one should you
use to determine if the result is statistically significant?

Q: Do you need a normalization step? What would you normalize against? Does
DESeq do it?

Q: What would you do to increase the statistical power of your expression analysis?

Q: In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data?