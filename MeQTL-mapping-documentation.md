#QTL mapping pipeline manual for mapping methylation QTLs
This is the cookbook for performing the meQTL analysis. This cookbook illustrates only a part of the capabilities of our software. [Additional analyses and advanced settings](https://github.com/molgenis/systemsgenetics/wiki/Additional-analyses-and-advanced-settings). 

##Questions or suggestions?
You can contact the authors of this software at westra.harmjan @ gmail.com, bonder.m.j @ gmail.com or lude @ ludesign.nl for questions or suggestions regarding the software or the manual. This manual was written in cooperation with Natalia Tsernikova, Marjolein Peters and Joyce van Meurs.

##Manual contents

1. [Downloading the software and reference data](#downloading-the-software-and-reference-data)
2. [Before you start](#before-you-start)
3. [Step by step QTL analysis](#step-by-step-eqtl-analysis)
    * [Step 1 - Preparation phenotype data](#step-1---preparation-phenotype-data)
    * [Step 2 - Preparation genotype data](#step-2---preparation-of-genotype-data)
    * [File Checklist](#file-checklist)
    * [Step 3 - Phenotype data normalization](#step-3---phenotype-data-normalization)
    * [Step 4 - MixupMapper](#step-4---mixupmapper)
    * [Step 5 - Determining the optimum number of PCs to remove](#step-5---the-optimum-number-of-pcs-to-remove)
    * [Step 6 - Perform the final QTL analysis](#step-6---perform-the-final-qtl-analysis)
4. [Additional analyses and advanced settings](#additional-analyses-and-advanced-settings)
    * [Cell type specificity analysis](#cell-type-specificity-analysis)
    * [Meta-analysis and settings file](#meta-analysis-and-settings-file)
5. [File formats](#file-formats)
    * [Probe annotation file](#probe-annotation-file)
    * [Phenotype file, covariate file](#phenotype-file-covariate-file)
    * [Genotype - phenotype coupling](#genotype---phenotype-coupling)
    * [TriTyper genotype data](#trityper-genotype-data)
6. [General software information](#general-software-information) 
    * [QTL Mapping](#qtl-mapping)
    * [Meta-analysis](#meta-analysis)
    * [Multiple testing correction](#multiple-testing-correction)
    * [MixupMapper](#mixupmapper)
7. [Frequently asked questions]()

##Downloading the software and reference data
You will need three programs for the complete analysis. 
	1) The software to process the methylation data. You can download the latest version of the 450K_DataProcessing R scripts [here](https://github.com/Bonder-MJ/450K_DataProcessing/archive/master.zip).
	2) The software to process and convert the genotype data.
	3) The actual QTL mapping software. You can download the latest version of the QTL mapping software [here](http://www.molgenis.org/jenkins/job/systemsgenetics/nl.systemsgenetics$eqtl-mapping-pipeline/lastBuild/).

%Add the data which is necessary%

Make sure to download `eqtl-mapping-pipeline-1.1.15-SNAPSHOT-dist.zip` or 
`eqtl-mapping-pipeline-1.1.15-SNAPSHOT-dist.tar.gz`

Please note that the manual refers to eqtl-mapping-pipeline.jar, while the name of the package described above may be different (because of different version numbers etc).

##Before you start

###Path definitions and commands
Please note that our software expects full paths, although shorter relative paths will also work in most cases. So, if you are on Windows, a full path to a genotype directory would be similar to `c:\path\to\genotype\dir\` and a full path to a file would be `c:\path\to\genotype\directory\file.txt`. Linux and Mac OS use different path separators. On these systems, these paths would be similar to the following `/path/to/genotype/dir/` and `/path/to/genotype/dir/file.txt`. Our main point here is that when pointing to a directory, use a 'trailing slash'

This manual will combine references to paths with commands that need to be issued for a certain task. For example, at some point in this manual we refer to your phenotype data as `traitfile`, which will be printed in a grey box. Commands will also be in grey boxes, and can make references to paths defined earlier (to keep the manual readable), as follows:

````
java -jar eqtl-mapping-pipeline.jar --mode metaqtl --inexp traitfile
````

To run the command in the example above, you have to replace the string `traitfile` with the full path of your `traitfile` after the command line switch `--inexp`. So if the full path to your `traitfile` would be `/path/to/traitfile.txt`, the final command would be:

````
java -jar eqtl-mapping-pipeline.jar --mode metaqtl --inexp /path/to/traitfile.txt
````

###Java Virtual Machine
Our software is written in Java, which makes the software both fast and portable across multiple operating systems. Executing a java program is similar to executing a normal program or app, although there are some considerations:

* QTL mapping heavily relies on available memory. Make sure your machine is 64-bit and has lots of memory installed (at least 4Gb). 

* Please make sure your version of java is up-to-date. Use at least the 64-bit version of Java version 6 (also called version 1.6.0). The software should also work on version 7 and higher. If you are running on Windows, you can download the so-called Java Runtime Environment (JRE) from: http://www.java.com. If you are running Linux, the virtual machine may be present in the proprietary section of your package manager, or may be available via http://www.java.com.

* Java executables are called jar-files. The meQTL mapping pipeline is such a jar-file. You can execute it by using the following command from a terminal / console:
```    
    java –jar eqtl-mapping-pipeline.jar 
```

* You need to specify the maximal amount of memory available to the program using the command-line switch `–Xmx` (case-sensitive!). It is also wise to set an initial amount of memory available to the program which can be specified with the `-Xms` option (case-sensitive!). The amount of memory can be specified in megabytes (using an m suffix) or in gigabytes (using a g suffix). To be sure your computer is running java at 64-bit, please add the switch `–d64`. These java VM switches (`–Xmx`, `-Xms`, `–d64` and others) should be called prior to the `–jar` switch. To be sure you have enough space to put SNP and probe information in you should also set `-XX:StringTableSize=`, chosing a prime number which is slighly higher than the amount of SNPs and probes combined will yield optimal performance. An example command which was used to map meQTLs in 100 samples on 400,000 probes and  10,000,000 SNPs will look like this:

```    
    java –d64 -XX:StringTableSize=15485867 -Xms20g –Xmx40g –jar eqtl-mapping-pipeline.jar 
```

* Try to increase the `–Xmx` amount when you get Out-Of-Memory-Errors or errors involving ‘heap space’.
* If the program return an " java.lang.OutOfMemoryError: PermGen space" error try adding `-XX:MaxPermSize=512m`, before the `-jar`. In the later releases of the software we use another representation of SNPs which needs another memory setting to be specified.

**IMPORTANT NOTE:** In this manual, we assume you understand the principle that you need to allocate sufficient amounts of RAM and therefore we excluded the VM switches from the example commands. Please be aware that you should use it, as some of the commands may require a substantial amount of memory (depending on your dataset and settings)!

###General information about software
* The meQTL mapping pipeline is a command line program. In order to help you a bit, an overview of available switch options is displayed when a command is incomplete or incorrect. Furthermore, each mode of the program also has its own overview of available switches with a small description of its functionality. For example: ```java –jar eqtl-mapping-pipeline.jar``` produces a list of available modes, while each individual mode gives information how to use this specific mode.
* The software is able to process GZipped text files for most of the input files (not files in .tar archives however), which allows you to save space on your hard drive.

#Step by step meQTL analysis
This is a step by step guide which will guide you through the meQTL mapping process. Our general method consists of six steps described below:

* [Step 1 - Preparation methylation data](#step-1---preparation-methylation-data)
* [Step 2 - Preparation genotype data](#step-2---preparation-of-genotype-data)
* [File Checklist](#file-checklist)
* [Step 3 - Methylation normalization](#step-3---Methylation-data-normalization)
* [Step 4 - MixupMapper](https://github.com/molgenis/systemsgenetics/wiki/MeQTL-mapping-documentation#step-4---mixupmapper)
* [Step 5 - Determining the optimum number of PCs to remove](https://github.com/molgenis/systemsgenetics/wiki/MeQTL-mapping-documentation#step-5---the-optimum-number-of-pcs-to-remove)
* [Step 6 - Perform the cis-QTL analysis](https://github.com/molgenis/systemsgenetics/wiki/MeQTL-mapping-documentation#step-6---perform-the-final-qtl-analysis)
* [Step 7 - Perform the trans-QTL analysis](https://github.com/molgenis/systemsgenetics/wiki/MeQTL-mapping-documentation#step-7---perform-the-final-qtl-analysis)

##Definitions
Througout the manual, references to different full paths will be made. Here is an overview of these paths:

* The methylation file will be referred to as `traitfile`
* The methylation annotation file will be referred to as `annotationfile`
* The full path of your genotype data will be referred to as `genotypedir`
* The file linking methylation id to genotype id will be referred to as `genotypemethylationcoupling`

Descriptions of each of these files and their usage is detailed below, and their formats are described in the data formats section which can be found in the general QTL mapping documentation.

##Step 1 - Preparation methylation data
Because our software uses a nonparametric test by default, you can use virtually any continuous data as trait values to map a variety of QTL effects. However, currently the normalization tools provided with this package are focused on array based (Illumina) expression data, preprocessed RNA-seq data (e.g. transcript level quantified data), (GC)-RMA processed Affymetrix data and includes some steps for the 450K methylation array. 

###Illumina 450K array based methylation data

Please start processing your data using the [450K_DataProcessing](https://github.com/Bonder-MJ/450K_DataProcessing) pipeline.

%Here information on how to use the 450K_DataProcessing pipeline%.

After processing the data using the 450K_DataProcessing pipeline please start using the normalize option in the eQTLMappingPipeLine. 

%Here information on how to use the eQTLMappingPipeLine --mode normalize pipeline%.

%Here was something about the probe annotation file, which we should make available online somewhere. [Probe annotation File](https://github.com/molgenis/systemsgenetics/wiki/MeQTL-mapping-documentation#probe-annotation-file). %

##Step 2 - Preparation of genotype data
Our software is able to use both unimputed called genotypes, as well as imputed genotypes and their dosage values. The software does however requires these files to be in [TriTyper](http://genenetwork.nl/wordpress/trityper/) format. We do however supply [Genotype Harmonizer](https://github.com/molgenis/systemsgenetics/wiki/Genotype%20Harmonizer%20Download) to harmonize and convert your genotype files.

%Add the description on how to use GH%
%>Filter SNPs, Harmonize to Giant, Convert% 

**Check the log of Genotype Harmonizer!**

#File Checklist
Before you continue in this manual, this is a good time check whether your files are in the correct format and whether you have all the required files ready.

* Check whether all required TriTyper files are in your `genotypedir`.
* Check whether the `traitfile` is properly normalized.
* Check whether you have an `annotationfile`, you should have downloaded this at the start.
* Check if the identifiers of samples is identicial in your methylation and genotype files. If not you should make a file to link the proper samples. This file is called a `genotypemethylationcoupling` file,  the format is described here: [Genotype - phenotype coupling](https://github.com/molgenis/systemsgenetics/wiki/MeQTL-mapping-documentation#genotype---phenotype-coupling). This file is optional, if the names are already matched this is not necessary. 

%This link should not be in our cookbook but in the general description of the files.%


***Now we are switching to the QTL mapping pipeline software***

##Step 3 - Methylation data normalization
Now we are going to normalize the data for the meQTL mapping. For the methylation data please follow these steps:

1. Quantile normalization
2. Probe centering and scaling (Z-transform): (Expression<sub>Probe,Sample</sub> = Expression<sub>Probe,Sample</sub> – MeanProbe) / Std.Dev.<sub>Probe</sub>
3. Principal component adjustment

We can run these normalizations by supplying the following command:

```
java –jar eqtl-mapping-pipeline.jar --mode normalize --in traitfile --out outdir --qqnorm --centerscale --adjustPCA
```

After these steps a tab-separated gzipped plaintext file is created with an identical number of rows and columns as the input file. This means these files can subsequently be used during eQTL mapping.

###Check your data
Running the general normalization procedure yields a number of files in the directory of your `traitfile`, or in the `outdir` if you specified one. The default procedure will generate files suffixes listed below. Suffixes will be appended in the default order as described above. Selecting multiple normalization methods will add multiple suffixes. 
 

|Suffix|Description|
|----|-----------|
|**QuantileNormalized**|Quantile Normalized trait data|
|**ProbesCentered**|Probes were centered.|
|**SamplesZTransformed**|Samples were Z-transformed.|
|**PCAOverSamplesEigenvalues**|Eigenvalues created during eigenvalue decomposition of the gene expression sample correlation matrix (created from the Quantile Normalized, Log2 Transformed, Z-transformed data)|
|**PCAOverSamplesEigenvectors**|Eigenvectors created during eigenvalue decomposition of the gene expression sample correlation matrix (created from the Quantile Normalized, Log2 Transformed, Z-transformed data)|
|**PCAOverSamplesEigenvectorsTransposed**|Eigenvectors transposed|
|**PCAOverSamplesPrincipalComponents**|Principal Components describing the sample correlation matrix (created from the Quantile Normalized, Log2 Transformed, Z-transformed data)|
|**nPCAsOverSamplesRemoved**|Expression data, Quantile Normalized, Log2 Transformed, Z-transformed, with n Principal Components regressed out.|


##Step 4 - MixupMapper
We have shown in a paper published in Bioinformatics ([Westra et al.: *MixupMapper: correcting sample mix-ups in genome-wide datasets increases power to detect small genetic effects*](http://bioinformatics.oxfordjournals.org/content/27/15/2104)), that sample mix-ups often occur in genetical genomics datasets (i.e. datasets with both genotype and gene expression data). Therefore, we developed a method called *MixupMapper*, which is implemented in the eQTL Mapping Pipeline. This program performs the following steps:
1. At first a *cis*-eQTL analysis is conducted on the dataset:
    -	using a 250 kb window between the SNP and the mid-probe position
    -	performing 10 permutations to control the false discovery rate (FDR) at 0.05
2. Calculate how well a gene expression array matches a genotype array. 
For details how this exactly works, please have a look at the paper or read the attachment. 

###Preparations/variables
1. Note down the full path to your TriTyper genotype data directory. We will refer to this directory `genotypedir`. 
2. Determine the full path of the trait data you want to use, and make sure this data is normalized (e.g. use Quantile Normalized, Log<sub>2</sub> transformed Illumina gene expression data, that has been corrected for eventual covariates.). We will refer to this path as `traitfile`. 
3. Locate your phenotype annotation file: `annotationfile`. Also note down the platform identifier `platformidentifier`.
4. (Optional) Locate your `genotypephenotypecoupling` if you have such a file. You can also use this file to test specific combinations of genotype and phenotype individuals. 
5. Find a location on your hard drive to store the output. We will refer to this directory as `outputdir`.

###Commands to be issued
The *MixupMapper* analysis can be run using the following command:

```
java –jar eqtl-mapping-pipeline.jar --mode mixupmapper --in genotypedir --out outdir --inexp traitfile --inexpplatform platformidentifier --inexpannot annotationfile --gte genotypephenotypecoupling
```

By default, the software tests all SNPs in your genotype data, having a minor allele frequency of > 0.05, a Hardy-Weinberg P-value > 0.001 and a call-rate > 0.95. If you want to test a subset of SNPs, create a text file (`snpfile`) with one column, one SNP identifier per row, and append the command above with the following command line switch `--snps snpfile` (remember to use the full path).

By default, the software uses 10 permutations to determine the False Discovery Rate (FDR) p-value threshold during the *cis*-eQTL mapping step. If you want to change the number of permutations (`nrperm`), you can append the command above with the following command line switch `--perm nrperm` (nrperm should be an integer).

If you are running the software in a cluster environment, you can specificy the number of threads to use (`nrthreads`) by appending the command above with the following command line switch `--threads nrthreads` (nrthreads should be an integer).

If you want to test all possible combinations in your dataset, you can append the command above using the following command line switch `--testall`.

Note that the `--gte` switch is optional, and only applies if you are using a `genotypephenotypecoupling` file.

If you want to use a set of QTLs that you have previously calculated (`eqtlfile`, for example from another dataset, which we do not recommend because of technical and biological differences between datasets), you can append the command above using the following command line switch `--eqtls eqtlfile` (remember to use the full path). The format of such file is described here: [QTL file](https://github.com/molgenis/systemsgenetics/wiki/MeQTL-mapping-documentation#qtl-file).

###Check your data
*MixupMapper* is a two stage approach. As such, the default procedure creates two directories in the `outdir` you specified: *cis*-eQTLs and MixupMapping. Both folders contain a different set of output files, described below.

####*cis*-eQTLs directory
This directory contains output from a default *cis*-eQTL mapping approach. The contents of this directory are detailed here: [QTL Mapping output - Text mode](https://github.com/molgenis/systemsgenetics/wiki/MeQTL-mapping-documentation#qtl-mapping-output---text-mode).

####MixupMapping directory


|File|Description|
|----|-----------|
|Heatmap.pdf|Visualization of overall Z-scores per assessed pair of samples. The genotyped samples are plotted on the X-axis, and the gene expression samples are plotted on the Y-axis. The brightness of each box corresponds to the height of the overall Z-score, with lower values having brighter colours. Samples are sorted alphabetically on both axes.|
|BestMatchPerGenotype.txt|This file shows the best matching trait samples per genotype: the result matrix (MixupMapperScores.txt) is not symmetrical. As such, scanning for the best sample per genotype may yield other results than scanning for the best sample per trait.|
|BestMatchPerTrait.txt|This file shows the best matching genotype sample per trait sample.|
|MixupMapperScores.txt|A matrix showing the scores per pair of samples (combinations of traits and genotypes). |

In the BestMatchPerGenotype.txt and BestMatchPerTrait.txt files, you can find the best matching trait sample for each genotyped sample and vice versa:

*   1st column = genotyped sample ID, or trait sample ID dependent on file chosen (see above)
*	2nd column = trait sample originally linked to genotype sample ID in column 1, or genotype sample originally linked with trait sample in column 1
*	3rd column = the MixupMapper Z-score for the link between the samples in column 1 and 2
*	4rd column = best matching trait (for BestMatchPerGenotype.txt) or best matching genotype (for BestMatchPerTrait.txt)
*	5th column = the MixupMapper Z-score for the link between the samples in column 1 and 4
*	6th column = this column determines whether the best matching trait or genotype is identical to the sample found in column 2

**Example of BestMatchPerGenotype.txt**
<pre>
Trait   OriginalLinkedGenotype  OriginalLinkedGenotypeScore     BestMatchingGenotype    BestMatchingGenotypeScore       Mixup
Sample1		Sample1		-11.357			Sample1		-11.357	false
Sample2		Sample2		-15.232			Sample2		-15.232	false
Sample3		Sample3		-3.774			Sample5		-6.341	true
Sample4		Sample4		-3.892			Sample6		-12.263	true
</pre>

###Resolving Sample mix-ups
As described above, the BestMatchPerGenotype.txt describes possible sample mix-ups in your data. Resolving sample mix-ups is however a bit of a puzzle: many things could have happened during hybridization to the genotype and gene expression chips. For example, samples could have been duplicated (hybridized to the array twice), contaminated, swapped or not hybridized at all. The MixupMapper tries to resolve these issues automatically, although you should always check in your logbook whether the proposed sample mix-ups actually make sense (for example, are the mixed-up samples located on the same row or column of the chip, was a complete row inverted, or was the RNA quality poor). For each match, a z-score is presented which describes how much the samples are alike. You should interpret the z-score as a distance measure, so the lower the z-score, the better the match.

You should read the output of the program as follows: for every genotype sample, a single gene expression sample is matched (it is the gene expression sample with the lowest z-score for the genotype sample). The assessed genotype sample ID is located in column 1, the matching gene expression sample is in column 4. The second column describes what assignment you gave to the gene expression sample (eg: to which genotype sample you think the gene expression sample belongs). Now, if the original assigned genotype sample in column 4 is identical to the genotype sample in column 1, there is no indication of a sample mix-up, and column 6 will be FALSE. However, if the sample names in column 1 and 4 are different, column 6 is TRUE and something might be going on with the samples.

Consider the following example:
<pre>
GT-1    Ex-1	-3.4	Ex-2	-10.6	TRUE
GT-2	Ex-2	-2.60	Ex-1	-9.5	TRUE
</pre>	

The example described here is to be considered a classical sample swap: you observe that Ex-2 matches GT-1 best, and that gene Ex-1 matches GT-2 best. In this case, you can see that column 6 is also TRUE for both samples: for GT-1, this means that not only Ex-2 is the best match for GT-1, but also GT-1 is the best match for Ex1 (eg: the relationship is bidirectional). If we now observe that for GT-2 this relationship is also bidirectional, and the z-scores in column 5 are very low (eg: below -4, although this depends on the dataset), we get a strong indication that these samples are swapped.  

Now consider the following example:
<pre>
GT-1    Ex-1	-3.4	Ex-2	-10.6	TRUE
GT-2	Ex-2	-9.5	Ex-2	-9.5	TRUE
</pre>

In this case, Ex-2 is matched to two genotype samples. This means that either GT-1 and GT-2 are identical, or Ex-2 is contaminated (eg: a mix of RNA of both GT-1 and GT-2). The problem here is to decide which sample to include and which sample to exclude. In such a case, the best choice will often be to stick with the original assignment provided by you, and exclude GT-1 (see column 7) even though the z-score is lower for the GT-1-Ex-2 match. The choice to exclude a sample should however not be made by a program: like described above, you should check whether things makes sense from the lab. The z-score can however give you an indication of how  much a gene expression sample resembles the genotype.

Finally, consider the following example:
<pre>
GT-1	Ex-1	-4.3	Ex-6	-10.4	TRUE
GT-2	Ex-2	-4.2	Ex-5	-9.60	TRUE
GT-3	Ex-3	-5.3	Ex-4	-10.4	TRUE
GT-4	Ex-4	-4.3	Ex-3	-9.60	TRUE
GT-5	Ex-5	-7.5	Ex-2	-10.4	TRUE
GT-6	Ex-6	-2.3	Ex-1	-9.60	TRUE
</pre>

The above example shows you an example of what a row inversion on a chip would look like: GT-1 matches Ex-6, GT-2 matches Ex-5, etcetera.

After checking the BestMatchPerGenotype.txt or BestMatchPerTrait.txt files, some samples can be identified as sample mix-ups. You can easily replace the mixed IDs in the `genotypephenotypecoupling` file, without the need to change the ExpressionData files (adjusted or not) themselves. Please check in your plate- and array layouts whether it was possible to make these sample mix-ups. If your layouts don’t give you any information on why a sample could have been mixed-up our best practice is to remove the sample pair from further analysis.

If you want to remove a sample after for example the mix-up step, remove the sample by either deleting it from your `genotypephenotypecoupling`, by setting the sample to ‘exclude’ in the ‘PhenotypeInformation.txt’, or by removing the sample from the gene expression data.
**Make sure that you never remove lines from the Individuals.txt in your TriTyper folder, as this will result in erroneous genotypes for the remainder of the samples.**

Always rerun the Sample Mix-up Mapper after removing or changing sample IDs and check whether the results become better. 

##Step 5 - The optimum number of PCs to remove
Prior to eQTL mapping, we would like to determine whether removing PCs increases power to detect *cis*- and *trans*-QTLs. For each PC removing step (during normalization), this method runs both *cis*- and *trans*-eQTLs mapping(to refresh your memory: [Step 3 - Phenotype data normalization](https://github.com/molgenis/systemsgenetics/wiki/MeQTL-mapping-documentation#step-3---phenotype-data-normalization)). 

1. To be able to determine the optimum number of PCs to remove, and to reduce calculation time, we ordinarily run the *cis*-analysis on a selection of about 300.000 SNPs (Illumina HumanHap 300K content) and the *trans*-analysis on a selection of about 5.000 SNPs (content of the GWAS database: Genome.gov/GWAS/). However, other selections of SNPs can be used as well as detailed below. At the end of the analyses, the program will produce a list with the number of significant *cis*- and *trans*-QTLs, for each increment of PC removal. Based on this list, a table will be created showing the optimum number of PCs to remove. **This analysis is optional**.
2. Because we have seen that some PCs explain genetic variation, we perform an additional analysis to only adjust for PCs that have no genetic association. To identify the PCs that have no genetic association, we perform a QTL mapping on the principal component eigenvector matrix (PCAOverSamplesEigenvectorsTransposed.txt.gz). We call PCs genetically associated when they have a FDR of 0 (thus selecting truly significantly affected components only). Subsequently, we repeat the *cis*- and *trans*-QTL analyses, although this time we do not remove PCs that are genetically associated. Additionally, this second step also writes new PC Corrected phenotype files, although this time, excluding those compontents with a genetic association.

###Preparations
1. Note down the full path to your TriTyper genotype data directory. We will refer to this directory `genotypedir`. 
2. Determine the full path of the trait data you want to use, and make sure this data is normalized (e.g. use Quantile Normalized, Log<sub>2</sub> transformed Illumina gene expression data). We will refer to this path as `traitfile`. 
3. Locate your phenotype annotation file: `annotationfile`. Also note down the platform identifier `platformidentifier`.
4. (Optional) Locate your `genotypephenotypecoupling` if you have such a file. You can also use this file to test specific combinations of genotype and phenotype individuals. 
5. Find a location on your hard drive to store the output. We will refer to this directory as `outputdir`.
6. Create (or download) a list of SNPs to use for the *cis*- and *trans*-QTL analyses, and save this in (a) text-file(s). Use a single column, and one line per SNP identifier. We will refer to these files as `cissnpfile` and `transsnpfile`. As with *MixupMapper*, SNPs will only be tested with a minor allele frequency of > 0.05, a Hardy-Weinberg P-value > 0.001 and a call-rate > 0.95. Examples of these files can be found here: [resources](https://github.com/molgenis/systemsgenetics/wiki/MeQTL-mapping-documentation/src/main/resources)

###Commands to be issued
To run the analysis, not taking into account the genetic association of PCs with SNPs, use the following command:

```
java –jar eqtl-mapping-pipeline.jar --mode pcaoptimum --in genotypedir --out outdir --inexp traitfile --inexpplatform platformidentifier --inexpannot annotationfile --gte genotypephenotypecoupling --cissnps cissnpfile --transsnps transsnpfile
```

If you want to run this analysis specifically for *cis*-QTLs, you can omit the `--transsnps transsnpfile` part of the command. Conversely, if you only want to run the *trans*-QTL analysis, you can omit the `--cissnps cissnpfile` part of the command.

To run the same analysis, taking the genetic association of PCs with SNPs into account (and to create the phenotype files that have been corrected with this approach), append the command above with the command line switch `--pcqtl`. 

If you are running the software in a cluster environment, you can specificy the number of threads to use (`nrthreads`) by appending the command above with the following command line switch `--threads nrthreads` (nrthreads should be an integer).

By default, the software uses 10 permutations to determine the False Discovery Rate (FDR) p-value threshold during the *cis*-eQTL mapping step. If you want to change the number of permutations (`nrperm`), you can append the command above with the following command line switch `--perm nrperm` (nrperm should be an integer).

Note that the `--gte` switch only applies if you are using a `genotypephenotype` coupling file.

###Check your data
After running the pcaoptimum command (both variants), the `outdir` will contain a number of directories from the performed QTL analyse. These folders will be named **Cis-nPCAsRemoved-GeneticVectorsNotRemoved** and **Trans-nPCAsRemoved-GeneticVectorsNotRemoved** (one folder per iteration of n PCs removed). The contents of these directories are detailed here: [QTL Mapping output - Text mode](https://github.com/molgenis/systemsgenetics/wiki/MeQTL-mapping-documentation#qtl-mapping-output---text-mode). If you have run the `--pcqtl` variant of this method, an additional folder will be created in the `outdir`, containing the QTL mapping on the PC eigenvectors. 

Additionally, at the end of the analyses, the program produces a table with the number of significant *cis*- and *trans*-QTLs for each increment of PC removal, the number of shared QTLs, and the number of QTLs with a different allelic direction compared to the number of detected QTLs using your input `traitfile` (this output will be printed on your screen). 

Furthermore, the program will produce a number of scatterplots in the `outdir` (x-axis: z-score for eQTLs after number of PCs removed, y-axis: z-score of eQTLs when 0 PCs removed) and some summary files. In excel, you can easily plot those PCA optimum numbers for both analyzes. 

Apart from QTL mapping results, the `--pcqtl` procedure will also produce new phenotype files in the same directory as your initial `traitfile`. These files have the suffix **-GeneticVectorsNotRemoved.txt.gz**. The format of these files is identical to the format of the input `traitfile` and can subsequently be used for QTL mapping.

##Step 6 - Perform the final QTL analysis
In a single command, the final QTL mapping can be performed. Standard settings for both *cis*- and *trans*-QTL mapping are: HWEP > 0.0001, MAF > 0.05, and Call Rate > 0.95. For *cis*-QTL mapping, the maximum distance between the SNP and the middle of the probe is 250.000bp. For *trans*-QTL mapping, the minimum distance between the SNP and the middle of the probe equals 5.000.000bp. To control for multiple testing, we perform 10 permutations, thereby shuffling sample labels, to calculate the false discovery rate (FDR) at 0.05 for both the *cis*- and *trans*-analysis.

###Preparations
1. Note down the full path to your TriTyper genotype data directory. We will refer to this directory `genotypedir`. 
2. Determine the full path of the trait data you want to use, and make sure this data is normalized (e.g. use Quantile Normalized, Log<sub>2</sub> transformed Illumina gene expression data, or any of the files produced in [Step 5 - Determining the optimum number of PCs to remove](https://github.com/molgenis/systemsgenetics/wiki/MeQTL-mapping-documentation#step-5---the-optimum-number-of-pcs-to-remove)). We will refer to this path as `traitfile`. 
3. Locate your phenotype annotation file: `annotationfile`. Also note down the platform identifier `platformidentifier`.
4. (Optional) Locate your `genotypephenotypecoupling` if you have such a file. You can also use this file to test specific combinations of genotype and phenotype individuals. 
5. Find a location on your hard drive to store the output. We will refer to this directory as `outputdir`.
6. (Optional) You can confine your analysis in several ways. For example, you can create a text-file with a list of snps (referred to as `snplist`; one SNP per line, single column), or a text file containing combination between SNPs and probes/traits/genes (referred to as `snpprobelist`; tab-separated, SNP identifier on first column, probe/gene/trait on second column).
7. (Optional) We have found that removing *cis* effects greatly enhances the power to detect *trans* effects. Consequently, our software provides a way to correct your `traitfile` data for *cis* effects. Note down the full path of the file containing the *cis*-QTL effects to be removed. We will refer to this file as `qtlfile`. The format of this file is identical to the [QTL file](https://github.com/molgenis/systemsgenetics/wiki/MeQTL-mapping-documentation#qtl-file). 
    - **Note:** Removing QTL effects only properly works on imputed genotype data. The program will not remove QTL effects when imputation dosages are not available.

###Commands to be issued

The default command for a *cis*-QTL analysis:

```
java –jar eqtl-mapping-pipeline.jar --mode metaqtl --in genotypedir --out outdir --inexp traitfile --inexpplatform platformidentifier --inexpannot annotationfile --cis
```

By replacing the `--cis` command line switch with `--trans` in the above command, a genome-wide *trans* analysis is performed. 

If you want to run both *cis* and *trans* analyses at once, you can supply the software with both command line switches:

```
java –jar eqtl-mapping-pipeline.jar --mode metaqtl --in genotypedir --out outdir --inexp traitfile --inexpplatform platformidentifier --inexpannot annotationfile --cis --trans
```

If you want to confine your analysis to a certain set of SNPs, you can append the command with `--snps snplist`. Alternatively, you can supply a combination of SNPs and traits/probes/genes by appending `--snpprobe snpprobelist`.

If you want to remove QTL effects before your analysis, append the command with `--reqressouteqtls qtlfile`.

If you are running the software in a cluster environment, you can specificy the number of threads to use (`nrthreads`) by appending the command above with the following command line switch `--threads nrthreads` (nrthreads should be an integer).

By default, the software uses 10 permutations to determine the False Discovery Rate (FDR) p-value threshold during the *cis*-eQTL mapping step. If you want to change the number of permutations (`nrperm`), you can append the command above with the following command line switch `--perm nrperm` (nrperm should be an integer).

You can set the maximum number of results returned (`nrresults`) in the eQTLs.txt.gz file by appending the command above with `--maxresults nrresults`. The default is 500,000. Please note that increasing this number also increases the memory usage of the program and the file size of the output files.

Note that you should apply the `--gte` switch if you are using a `genotypephenotype` coupling file.

By default, the program outputs results in a text-based format. However, for meta-analysis purposes, a binary format is also provided. You can switch to the binary format by appending `--binary` to the above commands. Tools to meta-analyze these binary files will be released at a later stage. You can also produce output in both text-based and binary formats, by appending `--text --binary` to the commands.

### QTL Mapping output - Text mode
This section describes the default output of a QTL mapping analysis. Depending on settings, one or more of the files below may not be present in your `outdir`.

|File|Description|
|----|-----------|
|DotPlot-FDR0.05.png|The x-axis depicts SNP chromosome position, the y-axis depicts the probe chromosome position. Each dot represents the position of a significant association.|
|eQTLProbesFDR0.05.txt|Contains eQTL results after correction for multiple testing. This file lists the strongest effect for each gene expression probe. FDR threshold value = 0.05.|
|eQTLSNPsFDR0.05.txt|Contains eQTL results after correction for multiple testing. This file lists the strongest effect for each SNP. FDR threshold value = 0.05.|
|eQTLs.txt|This file contains raw eQTL results on real data, not corrected for multiple testing: only the top 150,000 cis-eQTL results are shown, sorted by p-value.| 
|eQTLsFDR0.05.txt|This file contains all significant cis-eQTL effects. FDR threshold value = 0.05.|
|PermutedEQTLsPermutationRoundn.txt|This file contains eQTLs as determined based upon n permutation rounds. These files are used to calculate the FDR distribution.|
|eQTLsFDR0.05QQPlot.pdf|QQ plot of test statistics.|
|excludedSNPsBySNPFilter.txt|These SNPs are excluded by the user (by command)|
|excludedSNPsBySNPProbeCombinationFilter.txt|There are no gene expression probes located within 250.000bp of this SNP position.|

### QTL Mapping output - Binary mode
This section describes the binary output files generated using the `--binary` command line switch.

|File|Description|
|-----|----------|
|Dataset.ProbeSummary.dat|This file contains the basic description of the tested probes: chromosome, chromosome position, probename and gene symbol. This file defines the order of probes in the ZscoreMatrix described below.|
|Dataset.SNPSummary.dat|This file contains basic information on the tested SNPs: chromosome, chromosome position, minor allele frequency, HWE, call-rate, minor allele, the assessed allele, the number of samples for which there were genotypes available, and the position in the ZscoreMatrix|
|Dataset.ZscoreMatrix.dat|This file contains a matrix the size of the number of probes in Dataset.ProbeSummary x Dataset.SnpSummary. The binary contents (1 floating point value per probe) are gzipped per SNP, which makes fast random access possible.|
|Dataset-PermutationRound-n.SNPSummary.dat|SNP Summary for the permuted data analysis|
|Dataset-PermutationRound-n.ZScoreMatrix.dat|Zscore matrix for the permuted data analysis|
|excludedSNPsBySNPFilter.txt.gz|These SNPs are excluded by the user.|
|excludedSNPsBySNPProbeCombinationFilter.txt.gz|There are no gene expression probes located within 250.000bp of this SNP position.|
|ProbeQCLog.txt.gz|This file describes which probes have been excluded from analysis.|
|SNPQCLog.txt.gz|This file contains QC information for all tested SNPs, including MAF, HWE-pvalue and call-rate (which is always 1.0 for imputed SNPs).|



