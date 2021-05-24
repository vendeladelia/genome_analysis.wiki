For the Differential expression analys, DESeq2 in R was used. First, the two files containing the counts for the three replicates for BH and Serum were split resulting in six files, each containing the counts for one replicate. This information, together with additional, hard coded information about type of each sample, was used to create a DESeq Data Set which was then used to perform the differential expression analysis. After this, both an MA plot and a volcano plot was produced. In the MA plot, red dots refers to hits having a p-value lower than 0.05. In the volcano plot, red dots are hits with a p-value lower than 0.05 and a absolute value log2 fold change higher than 1 (meaning the difference in the expression being at least halved or doubled). Lastly, a table was achieved filtered for absolute value of log2 fold change >1 and p-value <0.05 and ordered after fold change. The table contained the gene IDs which could be used to identify which gene it is by searching the genome annotation. For complete code, see the script “09_DESeq_analysis.r”.

From the plots it is possible to see that we have significant changes in the expression, and especially that multiple genes are very upregulated in Serum since we have some very high values of log2 fold change.  

Volcano plot

![](https://github.com/vendeladelia/genome_analysis/blob/main/DESeq_plot.png)

MA plot

![](https://github.com/vendeladelia/genome_analysis/blob/main/DESeq_plotMA_p0.05.png)
  
From the table we see that all of the p-values are very low, therefore it is determined that the hits are statistically significant. The ten most upregulated genes in the analysis are summarized in the table below:

![](https://github.com/vendeladelia/genome_analysis/blob/main/DEA_table_high.png)

From this table, we see that there is a cluster (probably an operon) of pur-genes, genes involved in purine biosynthesis, which is most upregulated in the bacteria in serum. This result was also found in the article. Interestingly, among the highest differentially expressed proteins, a stress protein could be found, indicating that the cells were stressed in the serum environment. 
The ten most downregulated genes are summarized in the table below:

![](https://github.com/vendeladelia/genome_analysis/blob/main/DEA_table_low.png)

From this table, a cluster was found involved in acyl carrier protein, indicating that the cell don’t need this protein when it lives in serum. 

In conclusion, the same cluster of purine synthesis involved genes was found highly expressed in this study, just as in the article. 1292 genes was found differently expressed when filtered with an absolute value of log2 fold change of at least 1 and a p-value of maximum 0.05. This means that 40.18% of genes were differently expressed. When the p-value was lowered to 0.00001, this percentage was 36.67%.

In the article, four more genes (manZ, manY, pyrF, pyrK) were identified as important for the bacteria to survive in serum. However it was not stated if they were found upregulated or not. Therefore, these genes were also searched for in this project. Interestingly, manY was not found at all in the annotation. This indicates that our assembly is far from perfect and that there have probably been multiple misassembles leading to genes not being annotated. manZ was found in the annotation. However, in the differential expression analysis it had a log2 fold change of -0.278 and a p-value of 0.441. Therefore, it did not find any significant difference in expression between the two media. pyrF and pyrK were both found in the annotation and in the differential expression analysis, both with fold changes of around 1 and p-values of size around 10^-20. Therefore it can be concluded that both of these genes are approximately doubly expressed in serum, also indicating that they are important for the bacteria.


**Questions**

**If your expression results differ from those in the published article, why could it be?**

It does not differ in the sense that I also found the pur-cluster to be most upregulated in my analysis. However, the percentage of genes significantly expressed was higher in this study than in the article. This might be due to different filtering of the results and different methodology when performing the expression analysis. It is also possible that the mapping may be different due to variations in the genome assembly. Some RNAs may have mapped where they actually should not. 

**How do the different samples and replicates cluster together?**
 
From the plot from the counting with HTSeq, the replicates seem to cluster together nicely. Most visible dots seem to come in triplicates, indicating the three replicates having similar counts. This indicates that there are no large variations between the replicates which is good. However, there are large differences between the samples (between the red and green dots), indicating that we have large differences in the expression between the samples. 

**What effect and implications has the p-value selection in the expression results?**

The p-value shows the percentage of the results that is predicted to be false positives. For example, if we set a p-value of 0.05, we expect 5% of our results to be false positives, meaning they are wrong. This means that this is a way of filtering the results to know that the result we get is statistically significant and has not happened by pure chance. Therefore, when decreasing the allowed p-value, the number of hits in the differential expression analysis decreases, since we filter away such results that have a too high p-value and therefore might be wrong.
What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?
The q-value is similar to the p-value but it is adjusted for the false discovery rate (FDR). When many samples are analyzed, the FDR can propagate leading to a very high rate of false positives if one the p-value is used. The q-value instead adjusts for this and gives a better overview of the true number of false positives. Generally, when performing genomics the q-value should be used since there are so many samples. However, due to problems with calculating the q-value, the p-value was used in this study since they all were extremely low and therefore was determined to be statistically significant anyway.(1) 

**Do you need a normalization step? What would you normalize against? Does DESeq do it?**

When performing a differential expression analysis, the read counts have to be normalized to become comparable. Factors that are often needed to be considered are sequencing depth ( for example if one sample have double sequencing depth, it will seem like the expression is doubles even though it is the same), gene length (a longer gene get more reads mapped to it than a shorter one), RNA composition (if there are only a few differently expressed genes, differences in number of genes expressed or contaminations). Since in DESeq2 analysis, samples are only compared for the same gene individually, we do not need to consider the gene length. However, DESeq normalizes for sequencing depth and RNA composition using the median of ratios method.(2)

**What would you do to increase the statistical power of your expression analysis?**

The statistical power could be increased by using the q-value instead of the p-value, and also use a low q-value. It maybe also could be increased by performing additional normalization steps. 


**References**

1. Stephanie Glen. "Q-Value: Definition and Examples" From StatisticsHowTo.com: Elementary Statistics for the rest of us! https://www.statisticshowto.com/q-value/ (Retrieved 2021-05-22)
2. https://hbctraining.github.io/DGE_workshop/lessons/02_DGE_count_normalization.html (Retrieved 2021-05-22)
