The quality of the assembly is checked using Quast. This is important to do before going ahead with further analysis. Quast can be run with or without the reference genome, but works best with reference genome. The reference genome for our analysis is obtained from the article.

The command used for quast is:

> quast.py LeptospirillumT.contigs.fasta -R OBMB01.fasta -t 4

_-R takes the reference genome  
-t the number of threads used for the analysis_  

The result shows that 2 contigs aligned with the reference genome but in two pieces and hence it was classified as misassembled. The rest 5 contigs are either did not align with anything and therefore would not be used for further analysis.

The largest contig is aligned with reference genome and from the dot plot it shows that there are repeating regions. There is one in the starting of the genome, this might be due to overlapping of the circular genome. The other one is inverted one at the end of the sequence.

![workflow](https://github.com/akshaips/GenomeAnalysis/blob/master/images/Quast_output_paper_refe.jpeg)

**Figure 1.** Dotplot showing alignment between the 2 contigs from Quast and the genome from the article by Christel et al.

From the 2 contigs, the highlighed region shows the contig of length 42097, which is overlapping with the largest contig itself. Hence the smaller contig was removed from further analysis.

The larger contig is extracted [script](https://github.com/akshaips/GenomeAnalysis/blob/master/scripts/Extract_fasta_seq.py) and used for to generate dotplot.

![workflow](https://github.com/akshaips/GenomeAnalysis/blob/master/images/largest_contig_canu_paper_refe.jpeg)

**Figure 2.** Dotplot showing alignment between the largest contig and reference genome from the article. The repeated region in the beginning and inverted repeat in the beginning of the sequence can seen. 

To see the repeating region at the beginning of the contig, dotplot is generated for the largest contig with itself. It is seen that around ~20000 bp is repeating in the contig.


![workflow](https://github.com/akshaips/GenomeAnalysis/blob/master/images/largest_contig.jpeg)

**Figure 3.** Dotplot of largest contig with itself, which shows the repeating region at the top right and bottom left corner (which are start and end of the sequence).

It is important to remove this region. To find the location of repeats on the genes, NUCmer from MUMmer was used. The result of the NUCmer is used to identify the repeating region.This was later removed by samtools. 

The command used for nucmer and samtools are:

> nucmer -maxmatch -nosimplify LeptospirillumT.contigs.fasta LeptospirillumT.contigs.fasta
>
> show-coords -lrcTH out.delta > overlapping_coords.out
>
> samtools faidx largest_contig.fasta tig00000001:1-2546870 > largest_contig_after_trimming.fasta

|Start 1 | End 1 | Start 2 | End 2 | Length of match 1 | Length of match 2 | Percentage match | Contig number | Contig number|
|--------|-------|---------|-------|-------------------|-------------------|------------------|---------------|--------------|
|1 | 20164 | 2546870 | 2567031 | 20164 | 20162 | 99.89 | tig00000001 | tig00000001|
|2546870 | 2567031 | 1 | 20164 | 20162 | 20164 | 99.89 | tig00000001 | tig00000001|
|1130099 | 1135576 | 1205517 | 1200041 | 5478 | 5477 | 99.93 | tig00000001 | tig00000001|
|1200041 | 1205517 | 1135576 | 1130099 | 5477 | 5478 | 99.93 | tig00000001 | tig00000001|

**Table 1.** Table showing important data from the analysis. It can be seen in the first entry, the starting region is repeated in the end. There are other repeats in the middle which are not removed, they might be random repeats or functionally important part of the genome. The complete table can be found [here](https://github.com/akshaips/GenomeAnalysis/blob/master/Data/mummer/mummer_coord_data.csv)

The output of the samtools is used to create dotplot to see the result. 


![workflow](https://github.com/akshaips/GenomeAnalysis/blob/master/images/largest_contig_trimmed.jpeg)

**Figure 4.** Dotplot of largest contig after trimming with itself. It can be seen that the repeating region has been removed.

The result plot does not show repeats at the beginning or end of the sequence. Even though there are repeats in the middle of the sequence, they were kept as it is. The contig length decreased to 2546870 which is 22487 bp less than the largest contig from the paper. The output fasta is further used for annotation of genes.
