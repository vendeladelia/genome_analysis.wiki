Project plan for the lab in Genome Analysis. 

**Aim of project**

The aim of this project is to re-analyze the data from the paper “RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum” (Zhang et. al. 2017). E. faecium is know to cause bloodstream infections in hospitalized patients and the mechanism for how it can survive in the bloodstream is unknown. Therefore, the main aim of this project is to investigate different expression in E. faecium when it is grown in human serum compared to rich medium. What genes are up- or downregulated in the bacteria to enable it to survive in the bloodstream and cause infections? These identified vital genes could in the future be a potential target for antibiotics to fight E. faecium. 

**Analyses to perform and workflow of project**

To be able to answer the question about the different expressions, a genome assembly will first be performed. This will be performed from PacBio reads (long-reads) of the bacterial genome. Since we have long-reads, we will use Canu for assembling the genome due to it being a de novo whole-genome shotgun assembler specialized for long-reads. This is wiis approximated to take 4,5 h to perform. Since this is such a time consuming step, the processing of the RNA-seq could be started in parallel to this. Next, an assembly evaluation will be performed with QUAST which is approximated to take about 15 minutes. After this, a structural and functional annotation will be performed with Prokka due to it being compatible with prokaryotic genomes. The last step of working with only the genome is a synteny comparison with a closely related genome and this will be performed with Blastn. 

For working with the RNA-seqs, these reads will first have to go through some preprocessing since they have been sequenced with Illumina, leaving some adapters on them. First, their quality will be assessed with FastQ. Then they will be trimmed with Trimmomatic and will take about 50 min per file. This will be performed in parallel with the genome assembly. 

When both the genome and the RNA-seqs are ready, the RNA-seqs will be aligned against the assembled genome using BWA since this is suited for working with bacteria. This is approximated to take about 30 min for the paired-end reads and about 15 min for the single reads. Lastly, the differential expression analysis will be performed by first using Htseq for counting the reads mapping to the genome. This will take approximately 2-7 h for paired-end reads, and 10 min for single reads. The output from this analysis will then be used in DESeq2 to perform the expression analysis.

**Checkpoints**

Some checkpoints have been identified for the project. The first checkpoint is the 15th of April and before this, the genome assembly, assembly evaluation and structural and functional annotation should be done, together with at least some of the RNA-seq preprocessing. 

The next checkpoint is the 28th of April and until then the synteny comparison together with all RNA-seq preprocessing should be done. Also hopefully started with the RNA-seq alignment against the assembled genome. 

The last checkpoint is the 4th of May and until this all analysis should be done, meaning the differential expression analysis should have been performed. 

**Data management plan**

The plan is to structure the data in three main folders: analyses, code and data. In the analyses folder there will be subfolder containing the outputs from each analysis, one for the genome assembly (containing subfolders for assembly evaluation and structural/functional annotation), one for the synteny comparison, one for reads preprocessing, one for RNA-seq alignment against the genome and one for te differential expression analysis. In the code folder, all codes (scripts) used to perform all of the analyses will be stored. In the data folder, all raw data and metadata will be stored. 


**Goals and hypothesis**

This project procedure is inspired by the article “RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum” by Zhang et. al (2017). In this article they concluded that 27.8% of the genes were differentially expressed between the bacteria living in human serum and rich medium (BHI). A cluster involved in purine biosynthesis was found to be among the most upregulated genes in serum. 

The goal of this project is to recreate the results of the article. This includes performing a genome assembly from the PacBio sequencing of the genome, quality control, assembly evaluation, annotation and a synteny evaluation with a closely related genome. Then the Illumina sequencing data from the transcriptome will be trimmed, aligned to the assembled genome and a differential expression analysis will be performed. A goal is to find whole clusters of the genome that is differentially expressed in the different mediums, which then could have an important function for the bacteria to survive in human serum.

The hypothesis of the project is that the result from the differential expression analysis will be similar to the results in the article. This means that it is expected to be around 30% of the genes to be differentially expressed between the two mediums. It is also expected to find the purine biosynthesis cluster among the most upregulated genes. 
