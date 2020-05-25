## FastQC  
**1. What is the structure of a FASTQ file?**  
  FASTQ files contain a header which starts with "@" and the header name. The next line contains the sequence of DNA or RNA.  The third line contains "+" and  with the header name or without and followed by quality of the sequence (also called the phred score) in ASCII format. This format is repeated for multiple sequence in the file.  

**2. How is the quality of the data stored in the FASTQ files? How are paired reads identified?**  
  The quality of the data/sequence is present under each sequence after a header that starts with "+". The Phred score in ASCII format changes for each method of sequencing and it can max upto Phred score of 40. For paired end reads there will be another file containing the reverse strands with the same header name as forward strand's and in the same order as the file containing forward strands. The forward strand header follows by _1 and for reverse strand it is _2 with the header name.  

**3. How is the quality of your data?**  
  There were 215276 raw reads with 2998404754 bases having a coverage of 1199.36x. After the quality check and trimming, there were 10774 reads with 132551771 bases having a coverage of 53.02. This shows that 95% of the data is omitted due to low quality. This shows that only 5% of the DNA data is used for further analysis. For RNA analysis, it was seen that after trimming adapters most of the data was usable, only small proportion of adapters after trimming. The Phred score before trimming went up to 20 and after trimming it was above 28. Which shows a significant improvement in quality.  

**4. What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?**  
  In case of DNA, sample preparation and contamination would add a great chunk of low quality reads and insignificant data. But in case of RNA, it was seen that after trimming, the quality of the RNA improved to a great extend, suggesting that adaper region and primers added more to the low quality of the data. For DNA, this will cause low quality of assembly or coverage which can cause problem in further analysis like gene prediction, annotation etc. In case of RNA, since the reads were good, they were adequate for the analysis. In case of RNA, read count experiment does not need very high quality data, instead it just have to align with the genome.  

## Reads preprocessing  
**1. How many reads have been discarded after trimming?**  
  204502 reads in case of DNA and 95726240 reads in case of RNA.  
  
**2. How can this affect your future analyses and results?**  
  In case of DNA it increases the accuraty of assembly, due to removal of low quality reads. In case of RNA, there are many duplicates reads which are retained which says about the data being repetitive and have more coverage (unique reads = 35509742, duplicate reads = 356944074
). Removal of low quality reads and adapters are much important for accurate analysis. But if the removal has caused some bias, would pose missing of genes or expression data, which is rare since these tools are well made to overcome such cases.  
  
**3. How is the quality of your data after trimming?**  
  The Phred score of RNA reads improved from 20 to 28 and from the FastQC analysis it can be seen that most of the adapter has been ligated from the reads.  
  
**4. What do the LEADING, TRAILING and SLIDINGWINDOW options do?**  
  They help to adjust the quality of bases allowed in the reads. For SLIDING WINDOW, it checks for quality over a window of specific number of bases specified and checks the score. If the score obtained is less than defined by the user, it cuts the reads at the point. The LEADING and TRAILING do the same at start and end of the reads. They cut the reads till the user defined score has reached for the base.  

## Genome and Metagenome Assembly
**1. What information can you get from the plots and reports given by the assembler (if you get any)?**  
  There are multiple graphs output from canu. There are histograms for number of reads and read length in bins before and after correction, reads after and before trimming and deleted reads. Summary of all these are present inside the folder trimming.  

**2. What intermediate steps generate informative output about the assembly?**  
  The output containing trimming information and number of reads that are removed is one of the main informative intermediate step. The log files containing how many reads were further processed and used after each step of trimming is important, if were to tweak the parameters.  

**3. How many contigs do you expect? How many do you obtain?**  
  As per the paper data, there were supposed to be two contigs which is expected. But in the results there were 7 contigs, with largest one having almost equal number of bases as in the paper.  

**4. What is the difference between a ‘contig’ and a ‘unitig’?**  
  A contig consists of set of reads and overlap of all the reads, contig consists of one or more unitigs arranged in order. But unitig contain unique sequence up to repeat boundaries, with less than a read-length of repeat on each end. A good assembly include a large number of unitigs.  

**5. What is the difference between a ‘contig’ and a ‘scaffold’?**  
  A contig is a contiguous length of genomic sequence. A scaffold consist of contigs and gaps.  
  
**6. What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**  
  k-mers are subsequences of length k contained within a biological sequence and it is used to construct de Bruijn graph. Smaller k-mer length causes more overlap graphs and can identify even reads with small overlap, but which makes complicated de Bruijn graph to solve which is computationally expensive, a larger k-mer graph would decrease complexity of the de Bruijn graph and also can help cover the entire repeat region but would miss out region with small overlaps.   

**7. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**  
  This does removal of low quality reads and trimming of it. Which would help assembler to produce good quality assembly.

**8. How different do different assemblers perform for the same data?**  
  As well as the parameter changes obviously the result also changes. But even if the parameters are same, the initial seed which is chosen stochastically would result in changes in the final result.  

**9. Can you see any other letter appart from AGTC in your assembly? If so, what are those?**  
  There can be letters line N, K, Y, B etc. They represent ambiguous peaks at those positions, and polymorphism. It can be occurance due to more than 1 nucleotide at that position.  

## Assembly evaluation  
**1. What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**  
  N50 is defined as the smalled contig S in the sorted list of all the contigs, where the cumulative length of largest contig to contig S at least 50 % of the total length of the genome. This in N90 becomes 90% of the genome size. This is used to assess the quality of the assembly and larger the N50 and N90 are the number of contig decreases, which increases assembly quality.  There is no one shot answer for this, we need to consider the length of N50 to understand the quality of the assembly, the largest contig size to see the coverage on the reference genome, the total size of the genome and its completeness to compare with reference. It is best to analyse with all the features and plus with a reference genome if available.  
  
**2. How does your assembly compare with the reference assembly? What can have caused the differences?**  
  The output assembly is little shorter than the reference, it can be due to stochastic seed in canu assembler. But the genome aligns completely with the reference, indicating that they are almost same.  
  
**3. Why do you think your assembly is better/worse than the public one?**  
  There was a repeated sequence in my assembly in the end and has been removed. But it is still present in the paper one, hence mine is slightly better in this aspect. Otherwise all the regions look similar.  

## Annotation  
**1. What types of features are detected by the software? Which ones are more reliable a priori?**  
  The tool used for feature detection is prokka. It can identify features like CDS, rRNA, tRNA, signal peptide, genes, repeat region and misc RNA. Since the organism is prokaryote, we can rely on all the features by it.  

**2. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**  
  There are 2523 CDS, 111 signal peptides, 48 tRNA, 6 rRNA, 1 tmRNA, 8 misc RNA. The paper has 2486 CDS and 277 signal peptides but have same number of tRNA and rRNA.  

**3. Why is it more difficult to do the functional annotation in eukaryotic genomes?**  
  Because of the presence of exons and introns and multiple splicing of gene for a functional protein. It is hard to annotate since these protein can serve different function based on their splicing.  
  
**4. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**  
  There are 1028 hypothetical protein, this is due to prokka could not find gene with sufficient similarity to derive the function. This can be overcome by denovo annotation using different methods which is done by eggnoger and [Blast2go](https://github.com/akshaips/GenomeAnalysis/wiki/Analysis#93-annotation-with-other-software-blast2go) (using interpro and gene ontology).  

**5. How can you evaluate the quality of the obtained functional annotation?**  
  The first method would be checking using consensus of all these methods (pfam, interpro, gene ontology, cluster of orthologes, eggnoger etc) to arrive at a conclusion. Or It can be done using comparing with known organism and doing a bi-directional blast to find the genes which hit both the ways. This validates the result of our genes.  

## Homology search  
**1. How relevant is the output format that you choose?**  
  In my case, i used table format output of blast since the information needed was identity, coverage and gene id for analysis. This saves time to parse the output and get the result. But in some cases where alignment of the sequences are needed, appropriate output format has to be used. So choosing relevent output helps to parse the file and extract only the necessary information.  

**2. How do the resulting hits vary when you change the minimum e-value?**  
  The e-value determines how random the sequence was aligned with the target sequence. The lower it is the better. when minimum e-value is raised, it can cause to hit random region of the target sequence. To obtain more accurte result, the lower e-value has to be considered. For a smaller query sequence, the e-value might be higher due to random hits.  

**3. How is the alignment score calculated?**  
  The alignment scores are calculated using PAM and BLOSUM metrices for aminoacids. For gaps, there would be gap opening penalty and gap extension penalty (which is lower than opening penalty). Lower the alignment score, the better it is, since the hit region would be more identical/similar.  

**4. How important is the number of threads when you blast against a database, or against a particular sequence?**  
  The number of threads would split each blast search operation in each threads of the processer. This would enhance the speed of the blast output results. For instance, each sequence in the input file will be put in each thread for to search against the database.  

## Mapping  
**1. What percentage of your reads map back to your contigs? Why do you think that is?**  
  For continuous culture ~95% of the reads are mapped back to the contig but in batch culture around ~38% mapped back. This can be due to contamination in the cultures which gave less mapping back to the contigs. But there are other factors such as sample preparation which affected the result, which can be seen as the number of low quality reads ~8% in continous culture and ~232% in batch culture. Also there are ambiguous reads which also contributes to this problem.  

**2. What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?**  
  In eukaryotic organisms, there are intrones which causes gaps in the contigs while mapping the RNA reads back to it. There is another concern due to multiple splicing of proteins, which makes it harder also to map the RNA and get the proper count. This is not expected in case of prokaryotic organisms.   

**3. What percentage of reads map to genes?**  
  For continuous culture ~95% and for batch culture around ~38%.  

**4. How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?**  
  ~8.6 million reads did not map in continous culture and ~21.5 million reads in case of batch culture. This can mean that the sequence might have contamination, low quality reads and ambiguous reads. This changes as the experimental condition changes.  

**5. What do you interpret from your read coverage differences across the genome?**  
  It can be seen that most of the genes are expressed, but some are over and under expressed according to the condition. And some genes are exclusively expressed only in the particular condition.  

**6. Do you see big differences between replicates?**  
  There is change in the biological replicates but it does not differ much, but i contributes to the 9% of the changes in overall. The technical replicates which are considered are just copy of the same data, hence not considered for analysis.  

## Post-mapping analyses  
**1. What is the structure of a SAM file, and how does it relate to a BAM file?**  
  SAM file contains header for the read and name and position of the read on the reference sequence. It includes quality of the mapping, the sequence and quality score for the sequence. The BAM file is compressed version of SAM file.  

## Read counting  
**1. What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?**  
  The expression count varies from 0 to ~350000 per gene and almost all the genes are expressed. The count information to say whether the gene is expressed depends on the treshold we keep, if gene with lower count is considered for analysis, most of the genes can be said to be expressed. If genes which are highly expressed is the requirement, small count with a treshold can be said to be not expressed.  


## Expression analyses  
**1. If your expression results differ from those in the published article, why could it be?**  
  The expression data seems promising from the analysis using KEGG, where all the genes from the paper could be found. But if the data differs, it could be due to parameters set to remove low quality reads, the reference genome which was produced which might be missing the genes to get the RNA data to get mapped.  

**2. How do the different samples and replicates cluster together?**  
  The replicates seem to be clusterd together with only 9% of the data variance. And the samples from different condition vary by 86%, which is a promising result.  

**3. What effect and implications has the p-value selection in the expression results?**  
  The selection of p-value depends upon the stringency on the output. If two cultures with very small changes in the experimental condition should be treated with a higher p-value to find any difference. Else if major difference have to be analysed or showcased, lower p-value can be used.  

**4. What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?**  
  q-value tells about the p-value after takeing FDR into account, which is important in case of multiple testing. If there are multiple tests involved, q-value has to be considered.  

**5. Do you need a normalization step? What would you normalize against? Does DESeq do it?**  
  DESeq takes care of the normalization, hence raw data can be provided as input. Normalization is carried out as the number of genes in different conditions are different, the data has to be normalized.  

**6. What would you do to increase the statistical power of your expression analysis?**  
  Technical replicates can improve statistical power to an extend and can get void of technical errors. But to increase the power drastically, biological replicates are needed.  
