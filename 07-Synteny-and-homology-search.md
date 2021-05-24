For the synteny comparison, a closely related genome was first found with NCBI’s Taxonomy Browser. Enterococcus Faecalis was chosen as the closely related species and the genome was downloaded with the following commands:

`wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/393/015/GCF_000393015.1_Ente_faec_T5_V1/GCF_000393015.1_Ente_faec_T5_V1_genomic.fna.gz`

`wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/393/015/GCF_000393015.1_Ente_faec_T5_V1/GCF_000393015.1_Ente_faec_T5_V1_genomic.gff.gz`

Then this was run with blastn with the script “05_synteny_blastn.sh”. From the result it was possible to see that the chromosomes matched 251 places and it was also possible to see that some matching parts hade switched place in the chromosomes or were inverted. For example the first match goes from low to high position on the assembly, while from high to low on the e. faecalis genome. However, it was hard seeing any general trends from this output. Therefore, a BLASTn from the NCBI website was also performed. Then, the first 99900 bases of the assembly was blasted against e. faecalis. The best hit fount a query cover of 38% and sequence identity of 99.08% and e-value 0.0. This provides the information that at the positions where the genomes do match (probably at genes), they have very high sequence conservation, but overall, the genomes differ a bit. This however makes sense since bacteria are known for having a high evolving rate due to short generation time, high reproduction rate and processes like horizontal gene transfer.

![](https://github.com/vendeladelia/genome_analysis/blob/main/act.png)

A plot over the synteny was also obtained by running ACT on the command line. To be able to do so, blastn was run again and the output was given to a tabular format. From this plot, we can see that the sequences are very different and that there are no really large chunks of the chromosome that are homologous. This means that the bacteria evolves quickly since so closely related species are so different. 

Since two closely related species were so divergent, a synteny search was also done for a genome of the same species, but another strain. The genome were first downloaded with the following commands:

`wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/010/120/755/GCF_010120755.1_ASM1012075v1/GCF_010120755.1_ASM1012075v1_genomic.fna.gz`

`wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/010/120/755/GCF_010120755.1_ASM1012075v1/GCF_010120755.1_ASM1012075v1_genomic.gff.gz`

The following synteny plot was achieved:

![](https://github.com/vendeladelia/genome_analysis/blob/main/act_same_species.png)

Here, there are lot of large chunks that are identical in the chromosome. However, what is remarkable is that this is the same species, only another strain and there have still been large inversions and chunks that have moved around. It seems that the species have a very high evolutionary rate. 

**Questions**

**How relevant is the output format that you choose?**
The output format from the command line BLASTn was very relevant, but it was very hard to get an idea about how the homology and synteny between the genomes actually was. Therefore the plot was more helpful, and also the output from the website version of BLASTn, since it gives a better overview of how similar the sequences actually are. 

**How do the resulting hits vary when you change the minimum e-value?**
The e-value stands for the expected value and is a measure for the number of hits one expect to see by chance when performing the search. Therefore, the lower the better. If a higher e-value is allowed, more hits would be received, while if a lower one is allowed fewer hits would be received. However, in this case, both for the command line search and the web-based search, the e-value was 0.0. Therefore the best hits would not have changes when the e-value is lowered.(1) 

**How is the alignment score calculated?**
BLAST uses a substitution matrix for this, which gives scores for substitutions and gaps depending on how likely it is that they would happen by chance. For example, if it is the same nucleotide, a high score is assigned, if it is an unlikely substitution, a negative score is assigned. The alignment score is then calculated by summing up all these scores.(2) 

**How important is the number of threads when you blast against a database, or against a particular sequence?**
Multithreading can be a good idea when blasting against a whole database. This is because you then must perform multiple alignment and if we only use one thread (hence, one core) this will take a long time. If we instead use multiple ones, the alignments can be performed simultaneously in parallel which would speed up the process a lot. However, If we only align against one sequence, the threads does not matter that much since we only perform one single alignment which could not be performed in parallel on multiple cores. 


**References**
1. https://blast-ncbi-nlm-nih-gov.ezproxy.its.uu.se/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=FAQ (Retrieved 2021-05-21)
2. https://www-ncbi-nlm-nih-gov.ezproxy.its.uu.se/books/NBK62051/ (Retrieved 2021-05-21)

