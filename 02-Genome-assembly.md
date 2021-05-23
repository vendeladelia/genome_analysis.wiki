The genome assembly was performed with Canu with the shell script 01_genome_assembly.sh. In the program necessary modules are first loaded. Then when running Canu the prefix to the output files is determined to “assembly”, the out directory is specified and an approximate length of the genome. Lastly the type of sequencing technique is specified (PacBio) and lastly the path to all the files with the reads. From the assembly, eight contigs, one bubble and 26 unassembled pieces were found. The longest contig was 2.776 million nt which corresponds well to the length of the chromosome found in the article (2.765 million nt) so it can be councluded that this is the chromosome of the bacteria. It is also suggested circular which further supports this theory.


**Questions**

**What information can you get from the plots and reports given by the assembler (if you get any)?**

From the report in the file with the ending contigs.layout.tigInfo, there is information about what the assembly found. There is information about ID of each contig, the length, coverage, if it is a circular contig and some more meta data (see question about number of contigs for this information) The file with ending .report gives information about read lengths, k-mers used for raw and corrected reads and some summaries of for example overlaps and contig lengths. We can from this see that we had most reads in the length interval 1000-1443 (6934 reads) and then the number or reads in each length interval decreases. It is also found that 79679 reads were found having overlaps, while 21157 did not, which corresponds to 79% having overlaps. This is not great, but still a majority. In the end we get the information that it found eight contigs, one bubble and 26 unassembled pieces.(1)

**What intermediate steps generate informative output about the assembly?**

The assemble first perform correction of the reads which gives us valuable information about how many reads were corrected. In this case, 12762 reads are expected to be corrected, and 371 are rescued, meaning they do not contribute to the correction, like short plasmids and mitochondria DNA. We also see that 87703 reads are decided to be too short to correct. It also gives us information about the trimming of the reads.(1)

**How many contigs do you expect? How many do you obtain?**

From the article they found the chromosome of 2.765 million nt along with six plasmids, so in total we expect to find seven contigs. However, eight contigs was found and four were found circular, and one bubble was also found. Since all the contigs actually should be circular, this means that the assembler apparently didn’t managed to find all the intact contigs, but probably only found four intact contigs. The longest intact contig is 2.776 million nt long so this is probably the chromosome and the assembly seems quite good. Probably, two of our non-circular contigs should probably be merged into one circular plasmid, and the other two are probably in reality circular but just that the assembler did not manage to find this. This would sum up to seven circular contigs in the end. We get a long list of 26 unassembled pieces, and these are probably the pieces that are missing for the assembler to be able to find all plasmids correctly. 

**What is the difference between a ‘contig’ and a ‘unitig’?**

Contigs consists of unitigs. A unitig is a assembled set of overlapping fragments which have no competing choices. They are therefore a very high confidence assemble. Contigs instead consist of multiple unitigs assembled into a longer sequence but has a lower confidence. However, they are still a contigous sequence, therefore the name contigs.(2)

**What is the difference between a ‘contig’ and a ‘scaffold’?**

A scaffold instead consist of contigs that span over an even longer interval and may have a lower confidence. They may have gaps in the sequence.(2)

**What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small k-mer? And a big k-mer?**

K-mers are the “window” that is compared and matched between reads to be able to match them together into unitigs and contigs. The window can be of different sizes and in this project 16-mers (meaning windows of length 16 nt) was used for the correction of reads and 22-mers was used for trimming of the reads and assembling the unitigs. Problems with choosing a small k-mer is that it might not be specific enough since there is a greater chance that the pattern occurs just by chance the smaller k-mer is used. It is also a higher risk that there will be problems it there is repeats in the genome since the k-mer then will match way too much. The benefits is that it is likelier to find more overlaps since there is a higher chance of matching. For a longer k-mer the risk is that it is too specific so it won’t be able to match and we will miss a lot of overlaps. However, the problem with the repeats decreases, since the k-mer may be long enough to span out from the repeat and therefore be able to resolve it.(3)

**Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

This step, which Canu for example performs, corrects the reads before it assembles them. It improves the accuracy of the bases in the reads by finding high-error overlaps and then corrects the sequences. Some reads are also trimmed so some coverage is lost.(1)

**How different do different assemblers perform for the same data?**

In this project Canu was used for the assembly. This was chosen since the reads that were assembled were PacBio reads and Canu is specially designed for long-read sequencing technologies (such as PacBio) and should probably perform better than for example SOAPdenovo which is suited for short reads. Spades is suited for hybrid assemblies, meaning both short and long reads, so this might perform well on the PacBio reads only. However, it seemed unnecessary to choose Spades when only PacBio reads were to be assembled. In a study from 2017, Spades and SOAPdenovo is actually compared with the same data and it is shown that Spades manages to assemble the longest contigs(4). Therefore, it is reasonable to think that Spades at least would perform better than SOAPdenovo. Another article from 2017 reports that Canu actually performs better at lower coverage than Spades even though spades is complemented with Illumina data also(5). Canu also increases its performance with increased coverage longer than Spades do(5). From this we can draw the conclusion that Canu probably is the best one to choose for this project where only PacBio reads are used. 

**Can you see any other letter apart from AGTC in your assembly? If so, what are those?** 

I do not found any other letter in my assembly (apart from in the fasta headers of course). I could however imagine that it might be possible that there could be for example an N to show that the assembler hasn’t managed to determine what nucleotide is in that position. 

 
**References**

1. https://canu.readthedocs.io/en/latest/index.html
2. https://www.nbic.nl/uploads/media/PacBio_Hybrid_Assembly_Practical.pdf, Netherlands Bioinformatics Centre (2013)
3. Course material, Lecture "de novo DNA assembly algorithms", 2021-04-06
4. Barrero, R.A., Napier, K.R., Cunnington, J. et al. An internet-based bioinformatics toolkit for plant biosecurity diagnosis and surveillance of viruses and viroids. BMC Bioinformatics 18, 26 (2017). https://doi.org/10.1186/s12859-016-1428-4
5. Koren S, Walenz BP, Berlin K, Miller JR, Bergman NH, Phillippy AM. Canu: scalable and accurate long-read assembly via adaptive k-mer weighting and repeat separation. Genome Res. 2017 May;27(5):722-736. doi: 10.1101/gr.215087.116. Epub 2017 Mar 15. PMID: 28298431; PMCID: PMC5411767.
