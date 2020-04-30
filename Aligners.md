## Splice-Aware Aligners
TopHat uses BWT and global FM index. So it is time consuming but takes little memory.\
STAR uses suffix tree for indexing. So despite its fast speed. It takes large amount memory.\
Bowtie2, using BWT and FM indexing, has both of the advantages.\
HISAT extends the Bowtie2 by using global and local FM indexing. But is better at splice-alignment problems.
### HISAT2
- HISAT assumes error-free for all the searches and extension.
- optimised for reads from 75-150bp. but applicable to handle 250-300bp.
- HISAT uses backtrack strategy for mismatches/variants which is commonly used in BWT-based mapping algorithms.
- The Author suggests that HISAT's 2 FM index algorithm could be a framework for all other aligners...
- Methodology
  - Global search: By using global FM index, search the location of first 28bp of the read on the entire ref genome.
  - Local search: By using local FM index, search the location of the first 8bp of the remaining read on the locally FM indexed chunk of genome.
  - Extension: Given the coordinate of genome anchored by global/local search, direct compare the bp between ref genome and read. This step does not allow any mismatches. So if a mismatch is found, switch to local search for matches which has the same approach to handle mismatch as in BWA

Before running HISAT2, some preparations are needed:
- HISAT2 needs it own index files. pre-built index files used in HISAT2 can be downloaded or use hisat-build to build index. But the pre-built files are without info of splice site or exon.
 - HISAT2 provides scripts to extract exons and splice sites from GTF files and outputs .tsv files which can be used as argument by hisat2 command.
 - hisat-build consumes around 200Gb for whole genome with ss and/or exon option. So be aware of the RAM before use.

The great video explained HISAT2