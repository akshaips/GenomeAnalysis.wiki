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