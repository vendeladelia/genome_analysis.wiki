The structural an functional annotations was performed with Prokka, just as in the article. The code for running Prokka is in the script "04_annotation_prokka.sh". The output from the annotation was that 3126 coding sequences (CDS) could be found, 18 rRNAs, 70 tRNAs and 1 tmRNA. 

**Questions**

**What types of features are detected by the software? Which ones are more reliable a priori?**

It detects coding sequences (CDS) that either can have a function or are just annotated as hypothetical proteins, rRNAs, tRNAs and tmRNAs. The ones that are most reliable are the annotations that have a known function, which have corresponding proteins or functional sequences in a database. These are for example the rRNAs, tRNAs, tmRNAs and the CDS which are annotated as a known protein. Since these have been matched against sequences that we know have a function, these have a quite high confidence, while the ones annotated as hypothetical proteins are less reliable since we are not able to find any function connected to it. They are basically only a possible coding sequence, but we can not be sure. 


**How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**

The output from the annotation was that 3126 coding sequences (CDS) could be found, 18 rRNAs, 70 tRNAs and 1 tmRNA. The article predicts that the genome has 3095 coding sequences, but it is not stated how many rRNAs, tRNAs and tmRNAs are found. So, my annotation differs with 31 CDS from the article, which is very close since the total number of CDS is around 3000. The reason to why my analysis has a few more CDS is probably due to my assembly being longer then the one in the article.


**Why is it more difficult to do the functional annotation in eukaryotic genomes?**

One reason for this is that eukaryotes have introns and exons an alternative splicing. This means that from one ORF there can be multiple proteins since it can be spliced in multiple ways. It is also possible that there might be stop codons in the introns which may lead to the annotation being to short when the gene actually continues. The different exons might not have start and stop-codons which also make it hard to find them. Some of the exons may also be regulatory sequences and not coding sequences. They also often have quite short exons but very long introns which makes it even harder. It is also common that regulatory sequences and polymerase binding sites are further upstream a gene. Therefore it might be better to try to figure out where the actual transcription starts to annotate the genes. It can also be a good idea to verify the annotation with for example RNA and protein data. (2)


**How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**

1361 genes in the annotation is annotated as hypothetical proteins. This was found by running the command `grep 'hypothetical protein' annotation.faa | wc -l` where 'annotation.faa is our annotation file containing all fasta sequences of the annotations. The reson to why these are annotated as hypothetical proteins is due to that the software can not find any related proteins in the databases it uses to match against (for example UniProt and RefSeq)(1). This is 44% of our CDS, so this is a lot. One way to tackle this is to perform a better assembly, for example also use the Nanopore and Illumina reads for further verifying the assembly. If we provide a better assembly to Prokka, then we will also probably receive a better annotation since a lot of gaps in the assembly will be closed, and it is more likely to be correct. Another way could be to compare with a curated, annotated genome to see if there is some annotated genes there that has been annotated as hypothetical proteins.


**How can you evaluate the quality of the obtained functional annotation?**

One possible way of evaluating could be to compare the annotation to curated annotation of a curated genome in a database. Curated annotations have a high confidence of their annotation so if this looks similar to the own annotation, it is probably a good annotation. 


**How comparable are the results obtained from two different structural annotation softwares?** 

If we provide the same genome to two annotation softwares, in an ideal case where both of these softwares annotate the genome perfectly, they would yield the same result. Therefore, they would be very comparable. However, in real life, the softwares and genomes are not perfect. Different softwares may focus on different things and may take different features into account when annotating, such as start codons, stop codons, GC content, homology searches or different patterns, and therefore they may lead to different results. Generally, the best way would be to take as much features as possible into account.

**References**
1.	Seemann T. Prokka: rapid prokaryotic genome annotation. Bioinformatics. 2014 Jul 15;30(14):2068-9. doi: 10.1093/bioinformatics/btu153. Epub 2014 Mar 18. PMID: 24642063.
2.	Course material, Lecture "Annotation 2", 2021-04-19
