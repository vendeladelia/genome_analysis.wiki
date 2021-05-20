The RNA read quality was controlled with FastQC with the scripts “02_fastqc_RNA_control.sh” and “02_serum_fastqc_RNA_control.sh”. Since we were provided with already trimmed reads the quality already was very good for all these reads (all the quality scores were above 30). 


**Questions**

**What is the structure of a FASTQ file?**
A FASTQ file is similar to a FASTA file in the way that it has a header and the whole sequence of the read. But FASTQ additionally contain quality data for each base in the sequence which is written as so called ASCII characters. So first there is a line containing a header starting with @, the next line contains the sequence, the next line is a header but starting with +, and the next line contains the quality data in ASCII characters.(1)

**How is the quality of the data stored in the FASTQ files? How are paired reads identified?**

The quality of the data is stored in ASCII characters, one corresponding to each base (1). Paired ends can be identified since in that case, the ID for each read will come twice in the file, one for the forward read and one for the reverse read. However, in our case, separate files containing the forward and reversed reads are provided with the reads in the same order, so in this case they are not in the same file.  

**How is the quality of your data?**

![](https://github.com/vendeladelia/genome_analysis/blob/main/Fastqc_BH72.png)

As can be seen in the image above, the quality of the data is very good since all of the bases quality is above the score 30. It was also expected that the quality were going to be good since already trimmed reads were provided. 

**What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?**

There are no real issues in the data since the reads are of good quality. However, it is possible to see that the quality goes down at both the start and end of the reads, but especially at the end. This could be explained by for example phasing which is a problem when sequencing with Illumina. The reads come out of phase from each other, leading to mixed signals at the end of the sequencing. This may cause problems downstream analysis since bad quality could mean that the bases are incorrect and that they in that case will not map correctly to the genome.(2) 


**References**

1.	Course material, Lecture “Sequencing technologies - Output, quality etc”, 2021-03-25
2.	Pfeiffer, F., Gröber, C., Blank, M. et al. Systematic evaluation of error rates and causes in short samples in next-generation sequencing. Sci Rep 8, 10950 (2018). https://doi-org.ezproxy.its.uu.se/10.1038/s41598-018-29325-6
