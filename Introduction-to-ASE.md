#Background into Allele specific expression

This page is meant to give background information into allele specific expression.

##Allele specific expression?

Nearly all animals are diploid. 
This means the mother and the father of some animal both provide (almost) identical genetic information to the offspring.
Thus the offspring has genetic information in duplicate, through all its normal cells.
This duplicate information is interesting, as differences between the genetic information of each parent can change the inner working of the offsprings' cells, and subsequently the rest of the organism.

This software framework tries to find to what extent small changes in the genetic information between alleles (different version of the same gene) of the parents change the inner workings of a cell.
The framework uses quantitative sequencing data of multiple individuals to identify to which allele a sequence maps and later to identify the balance between alleles. 

#Examples of allele specific expression

To illustrate allele specific expression, two examples are given here:

### Fictitious example \#1: ASE of a single SNP in a gene:

We are interested if the gene "examplase" is under expression control of the genetic variant "rs3x4mpl3". 
In this example, rs3x4mpl3 is located in a transcribed region of examplase, thus we can measure how many reads from sequencing overlap examplase. 
rs3x4mpl3 is a single nucleotide polymorphism with two genotype: Adenine (A) and Guanine (G).  
Expression was measured in three individuals using RNA-seq and read counts over rs3x4mpl3 are shown below:

Indididual    | Reads with allele A | Reads with allele  G  | Genotype
:----------|:---:|:---:|:-------:
Suzie      | 22  |   2 | [A, G]
Peter      | 25  |   3 | [A, G]
Walt       | 43  |   0 | [A, A]

Here we see that two individuals have both alleles, while Walt does not have the G allele.

We can only identify allele specific expression when an individual is a heterozygote (having 2 different alleles) for a variant. 
As the balance between the two alleles cannot be determined if there is only one allele.

Based on this data we see that there is evidence that the A allele increases expression, as more reads map to the A allele in the heterozygote individuals.
How correct these results may be will be discussed in a later section.


### Fictitious example \#2: ASE of a gene based on a test snp:

Consider a gene examplase2  similar to example \#1 that may be under the influence of a variant (named "X") outside a the gene region as shown in the following example:
```

           -----------------------Some test region--------------------------

            Test SNP        |///////////gene region////////////|
              rsX                        examplase2

                                       region SNP #
                                1        2        3        4

Suzie:        Het              Het      Het      Het      Hom
Allele 1:   ~~~T~~~~~~~~~~~~|___A________T________G________C___|~~~~~~~~~~~~

Allele 2:   ~~~C~~~~~~~~~~~~|___G________A________A________C___|~~~~~~~~~~~~
                                
                                
Peter:        Het              Het      Hom      Hom      Hom
Allele 1:   ~~~C~~~~~~~~~~~~|___A________A________G________A___|~~~~~~~~~~~~

Allele 2:   ~~~T~~~~~~~~~~~~|___G________A________G________A___|~~~~~~~~~~~~


Walt:         Hom              Het      Hom      Het      Het
Allele 1:   ~~~C~~~~~~~~~~~~|___A________A________A________C___|~~~~~~~~~~~~

Allele 2:   ~~~C~~~~~~~~~~~~|___G________A________G________A___|~~~~~~~~~~~~


-------------------------------Legend:--------------------------------------

Het: Hetererozygote                     Hom:        Homozygote                         
"X": Position of the test SNP           [A,G,T,C]:  Base at SNP position
"~": Non SNP in  region                 "_":        Non SNP in gene region
``` 

Here
