## 1. Trimming - Trimmomatic 

**Q: How many reads have been discarded after trimming?**

A: No reads were discarded after trimming: 

<img width="182" alt="image" src="https://github.com/michaelkin1/Genome_analysis_michael_kinsella/assets/128709384/d907c4d2-073c-4416-9027-b5649293c6a3">


**Q: How can this affect your future analyses and results?**

A: Loosing reads could affect downstream analysis by for example loss of information, bias, etc. some reads that are discarded could contribute to relevant/important biological information that may be lost. 

**Q: How is the quality of your data after trimming?**

A: The quality is basically the same before and after trimming, suggesting that the rawdata (Illumina reads) were already trimmed. 

**Q: What do the LEADING, TRAILING and SLIDINGWINDOW options do?**

A: Trimming options:

LEADING: minimum quality score at 5' end, not meeting the requirement will discard those bases

TRAILING: minimum quality score at 3' end, not meeting the requirement will discard those bases

SLIDINGWINDOW: creates a window where if the average score of the bases within the window are discarded if it drops too low. 

## 2. Assembly - Canu & Spades

**Q: What information can you get from the plots and reports given by the assembler (if
you get any)?**

A: Often they will show information about the process which can be used for evaluation. Such as: number of contigs, contig size, potential misassemblies, etc. some assemblers can provide graph to give a graphical representation of contig connections. 

**Q: What intermediate steps generate informative output about the assembly?**

A: There are multiple steps that generative informative output. Preprocessing: trimming/filtering, can give information of discarded reads, etc. Read overlap analysis: gives information about overlaps such as lenght, quality, etc. Contig generation: FASTA, length, quality (etc.) of contigs. Note that these steps can vary depending on assembler. 

**Q: How many contigs do you expect? How many do you obtain?**


**Q: What is the difference between a ‘contig’ and a ‘unitig’?**

Contig: A contig is a contiguous sequence representing a stretch of DNA in the genome. It is formed by merging overlapping reads or fragments during the assembly process. Contigs do not contain gaps or unresolved regions.

Unitig: A unitig is a refined form of contig that represents a unique and non-redundant sequence in the genome. It is derived by resolving repetitive regions or resolving branching points in the assembly graph. Unitigs optimize the representation of unique sequences and can be longer than contigs.

**Q: What is the difference between a ‘contig’ and a ‘scaffold’?**

Contig: See previous question. 

Scaffold: A scaffold is a higher-level assembly structure that connects contigs. It represents the ordering and orientation of contigs, along with estimated gap sizes between them. Scaffolds provide information about the overall structure and organization of the genome by bridging the gaps between contigs.

**Q: What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?**

K-mers are sequences of lenght 'k' , taken from a long DNA-sequence that are used as building blocks for the assembly. The size of the k-mer depends on the data and goals. A small k-mer will be able to resolve complex and/or repetitive regions (higher sensitivity), but take longer and are more computationally heavy. A large k-mer will be less complex but are faster and can handle large genomes better (lower sensitivity). 

**Q: Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?**

It enhances the accuracy of subsequent assembly steps and improves the overall quality of the assembled genome, it includes error correction, consensus building and coverage improvement. 

**Q: How different do different assemblers perform for the same data?**

It can be quite different. Different assemblers can vary in mutilple ways such as algorithms used, parameter sensitivty, some assemblers are better suited for different types of data, etc. Not to mention that assemblers are stochastic. 

**Q: Can you see any other letter apart from AGTC in your assembly? If so, what are
those?**

I can't find any other letters in my assemblies. However, other letters such as N can be present in the assembly to represent unknown nucleotides or other ambiguous variations. 

## 3. Quality Control (Pre & Post trimming/Assembly) - MUMmerplot, BLAST, Quast, FastQC



### FastQC: 
**Q: What is the structure of a FASTQ file?**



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