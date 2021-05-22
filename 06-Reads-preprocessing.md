Since already trimmed reads were provided to this project, this was actually not necessary since the quality of all reads already was really high. However, trimming was tried anyway for one replicate. This was done with Trimmomatic and the full code can be found in the script “06_trimmomatic.sh”. LEADING, TRAILING and MINLEN was set to 36, this value was chosen since the read already had a quality of 32 as the lowest, so this was though to push up the quality even further. 

Before trimming			

![](https://github.com/vendeladelia/genome_analysis/blob/main/Fastqc_BH72.png)

After trimming

![](https://github.com/vendeladelia/genome_analysis/blob/main/Fastqc_BH72_after_trim.png)

As can be seen in the images, the quality of the data indeed went up to about 36 at its lowest. However, the original trimmed reads were used for further analysis in the project since they already had such good quality. 


**Questions**

**How many reads have been discarded after trimming?**

45772 reads (0.33%) was discarded after this trimming. 10.77% of the reads had only the forward strand surviving, while 0.79% only had the reverse strand surviving.

**How can this affect your future analyses and results?**
One risk when reads are deleted from the library is that we will miss the expression of some genes. If we are unlucky, we might delete all reads from one gene and then we would think that it is not expressed even though it is. It is also a problem that when we do the differential expression analysis, the count will actually not be the true counts since some of the reads have been removed due to poor quality. However, since they had such poor quality, they probably wouldn’t have mapped correctly anyway. It is a big problem if the read maps incorrectly so in that case it is better to remove them completely than to risk wrong mapping. 

**How is the quality of your data after trimming?**

As can be seen in the figures above, the quality after trimming increases even more, so the lowest quality is 36. This is really good quality, meaning that the reads probably will map well and correctly against the assembly. 

**What do the LEADING, TRAILING and SLIDINGWINDOW options do?** 

The LEADING option specifies the minimum quality that a base at the start of a read has to have to be kept (1). The TRAILING does the same thing, but instead looks at the end of the reads (1). For this analysis, both were set to 36, so the base had to have a quality above 36 to be kept. The sliding window spans the whole read with a window of a specified size, takes the average quality of the bases included in the window and remove them when the quality is below a specified limit (1). This was not used in this study since it was observed that the lowest quality of our data was in the ends of the reads, and it was hypothesized that the LEADING and TRAILING options would be enough to increase the quality. 


**References**

1. http://www.usadellab.org/cms/?page=trimmomatic
