The RNA-Seq reads alignment was performed with BWA. First, a BWA index was created with the script “07_bwa_index.sh”. Then for the three RNA files from bacteria in BH and the three RNA files from bacteria in Serum, BWA aln was run directly followed by BWA sampe which was piped into a bam-file with samtools. The full code for these analyses can be found in the scripts “07_BH_bwa_alignment.sh” and “07_Serum_bwa_alignment.sh”.


**Questions**

**What percentage of your reads map back to your contigs? Why do you think that is?**

This information was obtained by running samtools flagstat. For the analysis of the bacteria living in BH, the percentages of reads mapping to the contigs for the three files were 93.15%, 94.55% and 93.81% which adding up to a total of 93.84% of reads mapping back to the contigs. For the analysis of the bacteria living in serum, the percentages of reads mapping to the contigs for the three files were 92.21%, 93.60% and 92.79% which adding up to a total of 92.87% of reads mapping back to the contigs.


These are quite high scores, and the reason to why it is not 100 percent might be that we seemed to have a quite poor assembly coming to the plasmids. So a lot of RNAs are probably transcribed from the chromosome and can then be mapped since we have a quite good assembly of that, but the reads coming from the plasmids may not be able to be mapped. However, this percentage can be quite biased, since if a couple of genes are extremely highly expressed, these may be a very large proportion of the percentage. For example if these few but highly expressed genes are not able to be mapped, this will lead to a very low percentage of reads being mapped, even though these might be only a few genes and most genes actually are able to be mapped. So this could also have affected the result. 


**What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?**

One main issue is that we map the reads back to our assembled chromosome. There is always a risk that a de novo assembly is not correct. If there is a misassemble in the middle of a gene, these will lead to the mRNA not mapping. There is also a risk that there is errors in the mRNA reads which would also lead to them not mapping. A main difference between prokaryotes and eukaryotes is that eukaryotes have introns that are spliced away from the pre-mRNA. So, if we have sequenced mRNA from a eukaryote, it is not certain that it will match anywhere due to the gene containing the introns which does not exist in the mRNA. Prokaryotes does not have introns so it is probably simpler to map mRNA to the genome in prokaryotes. 


**What percentage of reads map to genes?**

This information was obtained by first running samtools stats on all six output files from BWA and finding the total number of reads in each replicate. Then the number of reads not mapping to genes were found by looking at the bottom of the output files from HtSeq. The percentage of reads not mapping to genes was found by dividing this number by the total number of reads. Then the percentage of reads mapping to genes were found by taking one minus this percentage. For the three replicates in BH the percentage of reads mapped to genes were 88.61%, 88.98%, 88.57%. For the three replicates in Serum the percentage of reads mapped to genes were 78.14%, 79.03%, 78.23%. So it seems like the are less reads that map to genes in the Serum samples. 

**How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?**

For the three replicates in BH the percentages of reads not mapping to genes were 11.38%, 11.02%, 11.43%. For the three replicates in Serum the percentages of reads not mapping to genes were 21.86%, 20.97%, 21.77%. So there are a significant amount of reads not mapping to genes. This might be because these reads are not genes, but for example regulatory RNAs or that the assembly is not good enough in the genes that the RNA should be mapped against. It is also prossible that the RNA migh be mapped wrongly and to a position it should not be mapped to.


**What do you interpret from your read coverage differences across the genome?**

This information was only obtained for one of the replicates in BH and one of the replicates in Serum to get examples of how it looks. First, samtools depth was run for the files which outputs the coverage at each position of the genome with the following commands:

`samtools depth -o ~/genome_analysis/analyses/07_bwa_alignment/BH_sampe/72_depth.tsv`

`samtools depth -o ~/genome_analysis/analyses/07_bwa_alignment/Serum_sampe/69_depth.tsv`

The coverage was then plotted against the positions in the genome for the 100 000 first positions with the script "07_coverage_ploting.sh", just to get an overview how it looks. The following plots were obtained:

![Coverage plot of one replicate in BH](https://github.com/vendeladelia/genome_analysis/blob/main/BH_coverage.png)

![Coverage plot of one replicate in Serum](https://github.com/vendeladelia/genome_analysis/blob/main/Serum_coverage.png)

We can see that the coverage varies a lot across the genome, both withing one sample but also between the samples. The reason to why it differs so much across the genome is probably because different genes are expressed in different amounts depending on how much of them the cell needs. Another reason to it varying is probably also due to that all positions are not expressed at all since they are not genes. If they are not genes, but for example regulatory elements or non-functional DNA, they are not expressed and no RNA reads will map back to them. It is also possible, since we are looking at Illumina data, that the reads might be too short to be able to span a whole gene, and therefore will not be able to map against it. 


**Do you see big differences between replicates?** 

If we look at the values for how much of the reads have been mapped against the genomes, we see that the values are very similar with percentages around 93%. So no, there are no big differences between replicates which is also what is expected. 


**Samtools question**

**What is the structure of a SAM file, and how does it relate to a BAM file?**

SAM stands for Sequence Alignment/Map format. It stores information from any type of alignment. These are very large files and therefore BAM files are often used instead since they are binary compressed SAM files and therefore much smaller but still contain the same information.(1) 


**References**

1. Course material, Lecture “DNA mapping and SNP calling”, 2021-04-28
