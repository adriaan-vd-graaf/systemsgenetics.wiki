#Introduction:

This section will describe the inner workings of how the Genetic data and sequencing data are combined in the 

- [[ASreads]]

section

And it will also discuss how ASE statistics are created in the 

- [[ASEperSNP]]
- [[ASEperRegion]]

sections.

For practical information on how the package can be run, please see [[Basic usage]] section and the links above.



# Extracting ASreads

ASreads will read a bam- and a genotype file and determine how many reads from the bam file map to either the reference- or alternative allele of a SNP.

This requires the following input: 

- Quantative sequencing experiment results in the .bam format
- A genotype file or directory in the TriTyper or vcf (slow) format
- A coupling file with the sequenced sample name and the corresponding individual in the genotype file

The first is required for knowing exactly how many reads of the sequencing contain some allele.
The second is required for knowing what genotype an individual has and combine this information with how many reads are reference and alternative
The third is to isolate which individual is used with which sample, because genotype files usually contain multiple individuals.

ASreads only uses the information of biallelic SNPs to contain complexity of the program.
ASreads does not take into account Genotyping quality, this may or may not be changed in the future, but this is dependant on the needs of the users.

#ASE statistics

ASE statistics are determined using maximum likelihood estimation in combination with a likelihood ratio test (LRT).
Five types of ASE statistics are determined in this package:

 - Binomial LRT P value
 - Per sample wise dispersion estimate
 - Beta Binomial LRT P value
 - Cell type specific binomial LRT P value
 - Cell type specific beta binomial LRT P value

These are described below:

### Binomial LRT P value

A binomial test can be done based on allele specific reads. 
The binomial test has a single parameter 'p' (chance of finding a reference read from a sample) which is then optimized by an analytical maximum likelihood solution, and compared to a fixed 'p' which is set to no allelic imbalance ( p = 0.5). 

The analytical maximum likelihood solution is determined by determining the proportion of reference reads: `(total reads ref) / (total AS reads)`


A P value is determined by doing a likelihood ratio test and determining the va

The null likelihood of the 



