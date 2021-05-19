For the assembly evaluation, two different software where used, Quast and MUMmerplot. These were run with the both scripts "03_assembly_eval_mummerplot.sh" and "03_assembly_eval_quast.sh". Quast gives valuable assembly statistics such as the N50 statistic when comparing the assembly to a reference genome while MUMmerplot outputs a dot-plot that compares the assembly with a reference genome. The reference genome was chosen to be the assembly that was created in the article this project builds on, and was achieved from ncbi with the following commands:

`wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/750/885/GCF_001750885.1_ASM175088v1/ GCF_001750885.1_ASM175088v1_genomic.fna.gz`

`wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/750/885/GCF_001750885.1_ASM175088v1/ GCF_001750885.1_ASM175088v1_genomic.gff.gz`


From Quast we achieved some valuable information, for example that the genome fraction that was managed to be aligned to the reference genome was 94%. This is a high value and gave the confidence that the achieved assembly was good. Also, the N50 value was 2775628, indicating that we have very long contigs in our alignment and that it is not split in small pieces. This value can be compared to the reference genome length, which is 2705529. So this indicates that we have very long contigs and not a fragmented alignment. This also increases the confidence of the assembly in comparison to the reference. 


![Dot-plot from MUMmerplot](https://github.com/vendeladelia/genome_analysis/blob/main/analyses/03_assembly_eval_mummerplot/corr_ref_assembly_subplots.png)

The dot-plot above was achieved from MUMmerplot. This clearly shows that for our first and longest contig (which is our chromosome, thus could be seen as the most important contig) was very well aligned to the whole reference genome since there is a long straight line in the middle. The line at the bottom left is in reality connected to the long one, but due to the assembly starting at a different point then the reference, it becomes split in the dot plot. There is also nice alignments to the other contigs, and the conclusion can be drawn that the assembly is good in comparison to the assembly created in the article.

**Questions**

**What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**
 
N50 is measure for how fragmented the assembly is. The definition is that N50 is the contig lengths such that if contigs of that length or longer is used, then these sum up to 50% of the bases in the assembly.(1) It is a good idea to also compare this value to the length of the actual genome to get a better idea for if the value is high or low. N90 is the same thing as N50, but instead this is for 90% of the bases.(1) These values gives a good measure for if the assembly is fragmented, and therefore may have a lower confidence. For this assembly, a very high N50 value in comparison to total size of the genome and a high genome fraction value was obtained, and these are good measures to indicate that this is a good assembly since it is clear to see that most (94%) of our assembly aligned to the reference. The high N50 value comes from that the assembly managed to assemble the whole chromosome into one scaffold, and therefore the length of the chromosome becomes our N50 value. However, this only gives us information about that the chromosome is not fragmented and no information about the plasmids since these are so short that their combined length does not add up to the length of the chromosome. It is always a good idea to wigh in as many measures as possible when evaluating and assembly. 

**How does your assembly compare with the reference assembly? What can have caused the differences?**

My assembly is longer (3153598 bp) than the reference assembly (2705529 bp). This might be because my alignment may have included some contigs that in reality shouldn’t be there. One of the reasons to my alignment having lower quality is probably that in the article, the data from PacBio, Nanopore and Illumina sequencing where all weighed together into the genome to increase the confidence of the assembly, while I only used the PacBio reads. They first assembled the genome with PacBio and then used Illumina and Nanopore reads to close any gaps. By also taking the reads from Nanopore and Illumina, I could have probably also improved my assembly to become more like the one in the article. Also, in the article, other software was used (Celera, BWA and SPAdes) which can also have caused the difference in the assembly. 

**Why do you think your assembly is better/worse than the public one?**

As discussed in the last question, this is probably due to that more data was used in the reference. By first assembling the PacBio reads, and then using Illumina and Nanopore to close the gaps in the assembly, more coherent contigs could be achieved. Also, three difference assemblers were used instead of one, which could also increase the quality of the assembly.


**References**
1. Course material, Lecture "de novo DNA assembly algorithms", 2021-04-07
