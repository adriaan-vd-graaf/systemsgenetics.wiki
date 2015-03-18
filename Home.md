![UMCG](https://github.com/PatrickDeelen/systemsgenetics/raw/master/umcg.png)  
This Systems Genetics repository contains several of the tools developed by the University Medical Center Groningen at the Genetics Department and the Genomics Coordination Center.

## QTL Mapping

A high speed QTL mapping [tool](https://github.com/molgenis/systemsgenetics/tree/master/eqtl-mapping-pipeline) allowing large scale meta-analysis. We also have an [[Allele Specific Expression]] analysis module.

* Analysis plan eQTL meta analysis: [[eQTL mapping analysis cookbook]]
* Analysis plan eQTL meta analysis: [[meQTL mapping analysis cookbook]]

## Genotype Harmonizer

The [[Genotype Harmonizer]] (GH) is an easy to use command line tool that allows harmonization of genotype data stored using different file formats with different and potentially unknown strands.

Linkage disequilibrium (LD) patterns are used to determine the correct strand GC and AT SNPs and by using the [[Genotype IO]] API we can import and export different file formats.

More info can be found [here](Genotype Harmonizer)  
The GH can be downloaded [here](Genotype Harmonizer Download)

## Genotype IO

The [[Genotype IO]] API is a JAVA library that allows accessing genotype data form difference sources in a uniform and fast manner. More information can be found [here](Genotype IO)
