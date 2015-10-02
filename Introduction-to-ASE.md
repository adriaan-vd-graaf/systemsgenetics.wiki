#Background into Allele specific expression

This page is meant to give background information into allele specific expression.

##Allele specific expression?

Nearly all animals are diploid. 
This means the mother and the father of some animal both provide (almost) identical genetic information to the offspring.
Thus the offspring has genetic information in duplicate, through all its normal cells.
This duplicate information is interesting, as differences between the genetic information of each parent can change the inner working of the offsprings' cells, and subsequently the rest of the organism.

This software framework tries to find to what extent small changes in the genetic information between alleles (different version of the same gene) of the parents change the inner workings of a cell.
The framework uses quantitative sequencing data of multiple individuals to identify to which allele a sequence maps and later to identify the balance between alleles. 

### Fictitious example \#1:

We are interested in well the gene "examplase" is under control of the genetic variant "rs3x4mpl3". 
In this example, rs3x4mpl3 is located in a transcribed region of examplase, thus we can measure  . 
rs3x4mpl3 is a single nucleotide polymorphism with two genotype: Adenine (A) and Guanine (G).  
Expression was measured in three individuals using RNA seq and read counts are shown below:

Indididual    | Reads mapping to A | Reads mapping to G  | Genotype
:----------|:---:|:---:|:-------:
Suzie      | 22  |   0 | [A, G]
Peter      | 25  |   0 | [A, G]
Walt       | 43  |   0 | [A, A]

Here we see that two individuals have both alleles, while Walt does not have the G allele. 
Also we do not see any reads that map to the allele with genotype G   