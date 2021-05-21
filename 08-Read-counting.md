The read counting was performed with HtSeq. To do this, a samtools index was first created and then HtSeq was run for all the bam-files from the BWA alignment for Serum and BH separately. This was performed with the scripts “08_BH_htseq_count.sh” and “08_Serum_htseq_count.sh”. Then the counts for the three replicates from BH and the three replicates from Serum was ploted together which can be seen below. This was done with the script “08_htseq_plot.r”. Observe that since there are three replicates for each sample, there are triplicates of the dots.

![](https://github.com/vendeladelia/genome_analysis/blob/main/htseq_distribution.png)

**Questions**

**What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?**

As seen in the plot, the distribution of the counts per gene is extremely varied, from 0 up to 350 000 counts so the genes are very differently expressed, both within the samples but also between them. However, it is hard to set an exact value for when we are sure that a gene is expressed. It is possible that a gene might be expressed, but that the RNA sequencing managed to miss that RNA and therefore it is not visible in the analysis. It is also possible that RNAs may be mapping to the wrong gene, indicating that it is expressed, while it is actually not. Because of this, it is hard to conclude if most genes are expressed since some might have been missed. But we can at least se that a lot of genes are expressed, but that there are also multiple genes that has 0 counts which indicates that they are not expressed. 
