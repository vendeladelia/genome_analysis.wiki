## **A daily log for each day of work.**

**Tuesday 6/4**

I finished my project plan as far as I could for now. I also connected my genome_analysis-folder to Github and created three subfolders to structure my data: data, analyses ans code. Also, I created a symbolic link to the raw data-folder for my paper and put it in my data folder. This was done by the following commands:

`cd genome_analysis/data/raw_data/`

`ln -s /proj/g2021012/1_Zhang_2017/*`


**Friday 9/4**

I wrote a script for the genome assembly with Canu and submitted it to Snowy. I also started a script for the quality control of the RNA-seqs with FastQC.


**Wednesday 14/4**

I modified the script for the quality control of the RNA-seqs and ran it for the RNA-seqs in BH. Then I created the script for the assembly evaluation with QUAST and ran it. Then I created the script for the structural and functional annotation with Prokka and ran it. Lastly, I created the script for the synteny comparison with a related genome and ran it. 

To be able to run QUAST a reference genome was needed. The reference genome was achieved with the following commands:

`wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/010/120/755/GCF_010120755.1_ASM1012075v1/GCF_010120755.1_ASM1012075v1_genomic.fna.gz`

`wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/010/120/755/GCF_010120755.1_ASM1012075v1/GCF_010120755.1_ASM1012075v1_genomic.gff.gz`


To do the synteny comparison, NCBI's Taxonomy browser was used to find a closely related species. Enterococcus faecalis was chosen and its genome was downloaded with the following commands:

`wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/393/015/GCF_000393015.1_Ente_faec_T5_V1/GCF_000393015.1_Ente_faec_T5_V1_genomic.fna.gz`

`wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/393/015/GCF_000393015.1_Ente_faec_T5_V1/GCF_000393015.1_Ente_faec_T5_V1_genomic.gff.gz`


**Tuesday 20/4**

I wrote a script for using trimmomatic and ran it on one of the already trimmed, paired RNA-Seq reads to see if there was a significant difference. A higher treshold for quality was set, and indeed the reads was trimmed a little when checked with FastQC. However, I decided to use the provided trimmed reads since the trimming was so little. 


**Friday 23/4**

I wrote three scripts for the alignment of the RNA-Seqs to the assembled genome with BWA. First one script was created for creating an index. Then two scripts were created for the actual analysis. 


** Wednesday 28/4**

Worked with the script for the HTSeq analysis. Struggled a bit with getting everything right.


**Thursday 29/4**

Finished the script for HTSeq analysis. Did the mistake to send all three files for the BH analysis together and the three files for the Serum analysis together. To make these work in the DESeq script, these were manualy split up into six separate files to easier be able to create a data frame. Also worked on the DESeq script, struggled a lot to understand how this worked.


**Monday 3/5**

Finished and sent the script for the DESeq analysis and received the results from the differential expression analysis and these looked very promising. 


**Monday 17/5**

Performed the QUAST evaluation again but with the correct reference genome, the last one was a different strain. Also performed MUMmerplot with this genome. 