[[_TOC_]]
# 1. Assembly
The objective of the analysis is to replicate the results and to add new results to the data. Assembly is first step to understand and predict the mechanisms involved in an organism. Genome assembly is carried on the PacBio reads from the article Christel et al. This is the starting point of both this project and the article Christel et al. The assembled genome is then further used for predicting genes present and to functionally annotate the same.

The software used for assembly is Canu, which supports assembly of PacBio read. The software does trimming of the data and correction on it. The trimmed reads of more than 1000 bp length and 0.045 fraction of overlap is used for assembly. The software performs quality assessment of the reads, therefore the raw reads are given as input without any quality assessment.

The command used for canu is:

> canu  -p LeptospirillumT -d LT-mix  genomeSize=2.5m stopOnReadQuality=false​ maxThreads=4 -pacbio-raw /home/akshaips/genome_analysis/raw_data/DNA/ERR2028???.fastq.gz


-p to set the file name prefix of intermediate and output files
-d to set the directory name for the output files
genomeSize is obtained from the paper and given as 2.5 million bases
stopOnReadQuality Canu evaluates the quality of the reads to be too low and stops the assembly, to avoid this it is set to FALSE
maxThreads determines the number of threads used by the software for calculation

There were 215276 raw reads with 2998404754 bases having a coverage of 1199.36x. After the quality check and trimming, there were 10774 reads with 132551771 bases having a coverage of 53.02. This shows that 95% of the data is omitted due to low quality, this my be due to experimental issues with sequencing and this was compensated by the large dataset which can cover the required genome size. 

The final result contains 7 contigs, with largest one having 2567031 bases long. This is little shorter than the sequence from the article, which has 2569357 bases. The quality of the assembly is analysed in the later stages.

# 2. Quality assessment (DNA assembly)