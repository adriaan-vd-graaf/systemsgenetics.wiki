This is the cookbook for performing the eQTL analysis. This software allows for eQTL mapping using linear models and direct meta-analysis of such data through weighted Z-score analysis. This cookbook illustrates only a part of the capabilities of our software. See for other options the other parts of the [wiki](https://github.com/molgenis/systemsgenetics/wiki/Additional-analyses-and-advanced-settings).


##Questions or suggestions?
You can contact the authors of this manual and software at patrickdeelen&nbsp;@&nbsp;gmail.com natalia.tsernikova&nbsp;@&nbsp;gmail.com, bonder.m.j&nbsp;@&nbsp;gmail.com, westra.harmjan&nbsp;@&nbsp;gmail.com, dashazhernakova&nbsp;@&nbsp;gmail.com or lude&nbsp;@&nbsp;ludesign.nl for questions or suggestions regarding the software or the manual. This manual was written in cooperation with Marjolein Peters and Joyce van Meurs.

##Manual contents

1. [Downloading the software and reference data](#downloading-the-software-and-reference-data)
2. [Before you start](#before-you-start)
3. [Step-by-step eQTL analysis](#step-by-step-eqtl-analysis)
  * [Step 1 - Preparation of expression data](#step-1---preparation-of-expression-data)
  * [Step 2 - Preparation of genotype data](#step-2---preparation-of-genotype-data)
  * [Step 3 - Formatting expression data](#step-3---formatting-expression-data)
  * [Step 4 - MixupMapper](#step-4---mixupmapper)
  * [Step 5 - Removing principal components](#step-5---removing-principal-components)
  * [Step 6 - Performing the cis-eQTL analysis](#step-6---performing-the-cis-eqtl-analysis)
  * [Step 7 - Performing the trans-eQTL analysis](#step-7---performing-the-trans-eqtl-analysis)


##Downloading the software and reference data
You will need three programs to perform the QTL analysis. 

- The [PLINK](http://pngu.mgh.harvard.edu/~purcell/plink/download.shtml) toolcase (v 1.07), to calculate MDS components.
- The software to process and convert the genotype data, please download [Genotype Harmonizer](https://github.com/molgenis/systemsgenetics/wiki/Genotype%20Harmonizer%20Download) version **1.4.9**.
- The actual QTL mapping software. You can download version **1.2.4D** of the software from the FTP, or you can find it here: [eqtl-mapping-pipeline-1.2.4D-SNAPSHOT-dist.zip](https://molgenis26.target.rug.nl/downloads/eqtl-mapping-pipeline-1.2.4D-SNAPSHOT-dist.zip) or 
[eqtl-mapping-pipeline-1.2.4D-SNAPSHOT-dist.tar.gz](https://molgenis26.target.rug.nl/downloads/eqtl-mapping-pipeline-1.2.4D-SNAPSHOT-dist.tar.gz)

Additionally you will need the following reference files:

- Giant genotype reference file, which can be downloaded [here](ftp://share.sph.umich.edu/1000genomes/fullProject/2012.03.14/GIANT.phase1_release_v3.20101123.snps_indels_svs.genotypes.refpanel.ALL.vcf.gz.tgz).
- The annotation files for the expression probes, which can be downloaded from the FTP. Please contact us if the annotation file for your platform is missing.

##Before you start

In this manual we assume that you have basic knowledge on how to work with the java Virtual Machine (VM) and the command line. If you are not sure about working with the command line, please have a look at our [introduction page](https://github.com/molgenis/systemsgenetics/wiki/CommandlineBasics) and/or check the information about the [Java VM](https://github.com/molgenis/systemsgenetics/wiki/CommandlineBasics#java-virtual-machine) (including the Java memory options). If you run into any problems with heapspace or out of memory errors please supply the `-Xmx` and `-Xms` command, see Java VM information. At each java command we supply the recomended settings.

##Uploading the results
We use an FTP server to collect all the results and log files. You can obtain an account via patrickdeelen&nbsp;@&nbsp;gmail.com. If you need any advice on how to work with a FTP server feel free to ask for help. Please also make sure to upload the log files of the steps where asked.

##Step-by-step eQTL analysis
This is a step-by-step guide which will guide you through the eQTL mapping process using our software. Our general method consists of seven steps described below:

* [Step 1 - Preparation of expression data](#step-1---preparation-of-expression-data)
* [Step 2 - Preparation of genotype data](#step-2---preparation-of-genotype-data)
* [Step 3 - Formatting expression data](#step-3---formatting-expression-data)
* [Step 4 - MixupMapper](#step-4---mixupmapper)
* [Step 5 - Removing principal components](#step-5---removing-principal-components)
* [Step 6 - Performing the cis-eQTL analysis](#step-6---performing-the-cis-eqtl-analysis)
* [Step 7 - Performing the trans-eQTL analysis](#step-7---performing-the-trans-eqtl-analysis)

##Definitions
Throughout the manual, references to different full paths will be made. Here is an overview of these paths:

* The expression file will be referred to as `traitfile`
* The probe/trait/gene annotation file will be referred to as `annotationfile`
* The full path of your genotype data will be referred to as `genotypedir`
* The file linking expression sample identifiers to genotype sample identifiers will be referred to as `genotypeexpressioncoupling`
* The file containing covariates will be defined as `covariatefile`

Descriptions of each of these files and their usage is detailed below, and their formats are described in the data formats section which can be found in the general QTL mapping documentation.

##Step 1 - Preparation of expression data
Because our software uses a nonparametric test by default, you can use virtually any continuous data as trait values to map a variety of QTL effects. However, currently the normalization tools provided with this package are focused on array-based expression data, array-based (Illumina) expression data, and preprocessed RNA-seq data (e.g. gene or transcript level quantified data) or (GC)-RMA processed Affymetrix data. 

Please format your expression data in a simple tab separated text file. The format of this file is described here: [Phenotype file, covariate file] (https://github.com/molgenis/systemsgenetics/wiki/File%20descriptions#phenotype-file-covariate-file).

eQTL mapping will require an annotation of the probes/traits/genes in your `traitfile`. We store this annotation in a separate file. The format of this file is described here: [Probe annotation file](https://github.com/molgenis/systemsgenetics/tree/master/eqtl-mapping-pipeline#probe-annotation-file). 

###Illumina array-based expression data

Because Illumina has several ways to annotate and preprocess their gene expression arrays, we provide detailed instructions below, that will yield raw, untouched gene expression levels.

Please use the GenomeStudio files of your expression arrays. 

:exclamation: **Important:** Please do not use any normalization, transformation, imputation, or background correction method that is offered by Illumina’s GenomeStudio! Just load your raw data, without doing any of the above.

* Export a so-called ‘Final Report’ using GenomeStudio, including array_address_id (as the probe identifier) and the average expression signals per sample for all probes (click 'Analysis' in the top menu bar, then 'Reports').
* If you create more than one Final Report, merge the Final Reports, so that all data will be combined in one Expression Matrix File
* Rows should contain the different probes, and columns should contain the different sample IDs
* Remove any header information that Genome studio might produce: the header of the matrix is expected at the first row
* Create a new header (expected at the first row and column) for both rows and columns, describing the sample names (columns) and the probe IDs (rows). Note that you use the probe array address for your platform as the probe name.
* The final file should look like this format: [Phenotype file, covariate file] (https://github.com/molgenis/systemsgenetics/wiki/File%20descriptions#phenotype-file-covariate-file).

###RNA-seq data
If your data contains RNA-seq data please contact us before starting to work with the expression data. It is possible to perform step 2.

###Affymetrix array-based expression data
If your data contains Affymetrix data please contact us before starting to work with the expression data. It is possible to perform step 2.

##Step 2 - Preparation of genotype data
Our software is able to use both unimputed called genotypes, as well as imputed genotypes and their dosage values. The software, however, requires these files to be in [TriTyper](https://github.com/molgenis/systemsgenetics/wiki/File%20descriptions#trityper-genotype-data) format. We provide [Genotype Harmonizer](https://github.com/molgenis/systemsgenetics/wiki/Genotype-Harmonizer) to harmonize and convert your genotype files. However, we first need to calculate MDS components to correct the expression data for population stratification.

###Step 2A - Correction for population stratification.

You will need to correct the expression data for 4 MDS components during the gene expression normalization step. First we need to get our data into the PLINK format. It is recommend to use the binary PLINK format and you should therefore have these files: mydata.bed, mydata.fam and mydata.bim. 

:pushpin: Note: this step should be performed using the **nonimputed** **autosomal** SNPs. If you run into problems feel free to contact patrickdeelen&nbsp;@&nbsp;gmail.com for advice. It is also recommended to use pruned results. Please have a look at the PLINK manual (http://pngu.mgh.harvard.edu/~purcell/plink/summary.shtml#prune) on how to obtain this.

Because PLINK uses complete linkage agglomerative clustering based on pairwise identity-by-state (IBS) distance, we first need to execute this command:

`plink --bfile mydata --genome` which creates the file plink.genome. 

This file will have as many rows as there are unique pairs of individuals in the sample. For large samples with thousands of individuals, this file will take a considerable time to generate. 

To obtain these MDS components, you can use a simple command using the PLINK tool to create a multidimensional scaling matrix. The command line will look like this:

`plink --bfile mydata --read-genome plink.genome --cluster --mds-plot 4`

This command creates the file plink.mds which contains one row per individual with the following fields:

* FID - Family ID;
* IID - Individual ID;
* SOL - Assigned solution code;
* C1 - Position on first dimension;
* C2 - Position on second dimension;
* C3 - Position on third dimension;
* C4 - Position on fourth dimension;

You can find more information on [PLINK website](http://pngu.mgh.harvard.edu/~purcell/plink/strat.shtml)

:white_check_mark: Please upload your log file to the central server.

###Step 2B - Convert data to the TriTyper fileformat.
For the eQTL mapping the data needs to be in TriTyper format. Using [GenotypeHarmonizer](https://github.com/molgenis/systemsgenetics/wiki/Genotype%20Harmonizer%20Download) one can harmonize and convert genotype formats. In this step we will directly harmonize, filter and convert the genotype data. The data is harmonized to be matched to the [GIANT release of 1000G](ftp://share.sph.umich.edu/1000genomes/fullProject/2012.03.14/GIANT.phase1_release_v3.20101123.snps_indels_svs.genotypes.refpanel.ALL.vcf.gz.tgz). You can either run this step per each chromosome separately or for all chromosomes at once.

:exclamation: **Important:** If you are using imputed genotypes, make sure to use as an input format a file that contains the probabilities or dosages and not just genotype calls. In case of doubt please contact patrickdeelen&nbsp;@&nbsp;gmail.com

:pushpin: Note: please make sure to use verion 1.4.6, 1.4.7 or 1.4.9 of the Genotype Harmoinzer.

`java -Xmx10g -Xms10g -jar ./GenotypeHarmonizer.jar -i {locationOfInputData} -I {InputType} -o {Outputlocation} -O TRITYPER -r {locationOf1000G-GiantVcfs} --refType VCF_FOLDER --update-id -cf 0.95 -hf 0.0001 -mf 0.01 -mrf 0.5 -ip 0`

Input arguments: `-i` location of the input data, `-I` [input type](https://github.com/molgenis/systemsgenetics/wiki/Genotype-Harmonizer#--inputetype---reftype-options), `-o` output location, `-O` output type TRITYPER, `-r` location of the reference data, `--refType` type of reference data. See the Genotype Harmonization manual for further [details](https://github.com/molgenis/systemsgenetics/wiki/Genotype-Harmonizer#arguments-overview) on the input flags. 

Note: it is not recommended to exclude samples at this step. This can easily be done at a later stage using the genotype to expression coupling file. Having all samples will help resolve possible sample mixups in step 4 more accurately.

:white_check_mark: Please upload your log files to the FTP server.

If you ran the GenotypeHarmonizer per chromosome, you now need to merge all TriTyper folders per chromosome to one TriTyper folder containig data from all chromosomes. By using the following command you merge the individual TriTyper folders.

`java -Xmx2g -Xms2g -jar ./eqtl-mapping-pipeline.jar --imputationtool --mode concat --in {folder1;folder2;folder3;ETC} --out {OutputFolder} `
 
Input arguments:`--in` is a semicolon-separated list of input TriTyper folders with information per chromosome, `--out` is the output location of the merged TriTyper data. Note: in case of problems try putting quotes (`"`) around your list of input folders

Great! You now have your genotype and expression data ready to go!

##File Checklist
Before continuing, now is a good time to check whether your files are in the correct format and whether you have all the required files ready. Please check the following:

* All required [TriTyper files](https://github.com/molgenis/systemsgenetics/wiki/File%20descriptions#trityper-genotype-data) are in your `genotypedir`.
* The expression files are formatted properly.
* You have an `annotationfile` (you should have downloaded this from the FTP at the start).
* The identifiers of samples are identicial in your expression and genotype files. If not, you should make a file to link the proper samples. This file is called a `genotypeexpressioncoupling` file,  the format is described here: [Genotype - phenotype coupling](https://github.com/molgenis/systemsgenetics/wiki/File%20descriptions#genotype---phenotype-coupling). This file is not necessary if the names are already matched.

##Step 3 - Formatting expression data

###Step 3A - Removing outliers from expression data
Before performing the actual normalization it is essential that we remove outlier samples. These can easily be detected by performing a PCA on the data without prior centring of the expression values. 

`java -Xmx10g -Xms10g -jar eqtl-mapping-pipeline.jar --mode normalize --in traitfile --out {tmpoutdir} --qqnorm --logtransform --adjustPCA --maxnrpcaremoved 0 --stepsizepcaremoval 0 2>&1 | tee {tmpoutdir}/outlierDetection.log`

Use the command below to extract the first 2 principle components. Please plot these components. You might observe a few clear outliers: please remove these samples from the analysis (see instruction below). In case of doubt feel free to contact patrickdeelen&nbsp;@&nbsp;gmail.com for support, please provide a plot of the first component.

`zcat ***.QuantileNormalized.Log2Transformed.PCAOverSamplesEigenvectors.txt.gz | awk 'BEGIN {OFS="\t"} NR == 1 {print "Sample","Comp1","Comp2"} NR > 1 {print $1,$2,$3}' > pc1_2.txt`

You can use the R code below to create a plot of these components and create a file with samples to include.

```R
pc1_2 <- read.delim("pc1_2.txt")

plot(pc1_2$Comp1, pc1_2$Comp2, xlab = "Component 1", ylab = "Component 2")

#
## Please fill in the outlier cut-off below
#
outlierCutoff <- #

pdf("OutlierDetection.pdf")
palette(c("dodgerblue2", "red2"))
plot(pc1_2$Comp1, pc1_2$Comp2, xlab = "Component 1", ylab = "Component 2", col = as.numeric(pc1_2$Comp1 < outlierCutoff)+1, main = paste("Removed", sum(pc1_2$Comp1 < outlierCutoff), "expression outlier samples"))
abline(v=outlierCutoff, col = "red2")
dev.off()

write.table(pc1_2$Sample[pc1_2$Comp1 >= outlierCutoff], file = "includedExpressionSamples.txt", row.names = FALSE, col.names = FALSE, quote = FALSE)
```

:white_check_mark: Please upload your log file and the **plot** of the first two components to the FTP server.

After you uploaded the plot and the log to the FTP server, it is wise to remove most of the data in the tmpoutdir. The data, apart from the log and the pc1_2.txt, is no longer needed.

###Step 3B - Expression data normalization
After removal of low quality samples we go for the actual normalization. Generally, continuous trait data need to be normalized prior to applying statistical testing. Our software package provides different ways of normalizing your data contained in the `traitfile`. 

Our general normalization strategy for Illumina array-based expression data consists of the following steps:

1. Quantile normalization
2. Log<sub>2</sub> transformation
3. Probe centering and scaling (Z-transform): (Expression<sub>Probe,Sample</sub> = Expression<sub>Probe,Sample</sub> - MeanProbe) / Std.Dev.<sub>Probe</sub>
4. Removal of covariates - Correct gene expression data for the first 4 MDS of the GWAS data - to remove possible population stratification
    * We run a Generalized Linear Model with the probes as dependent variables, and the GWAS PCs as orthogonal covariates. For the remainder of the analysis, we use the residuals of this model.
5. Principal component adjustment
    * In the Principal Component Analysis, the software tries to convert the normalized and standardized expression results into a set of values of uncorrelated variables called Principal Components (PCs). The number of PCs is equal to the number of samples, and the first PCs explain a higher variance than the last PCs. By adjusting the normalized and standardized expression data for a set of PCs (like we did with the removal of the covariates - use of a Generalized Linear Model), we try to remove batch effects in the data. Note: the PCs will be used in Step 5.

This step should be performed only on samples that are not marked as outliers in the previous step. To do this we need a file with the identifiers of the samples to **include**. Each sample identifier should be on a separate line and no header should be used. If you used the example R script you can use `includedExpressionSamples.txt` or you can make it based on the first column in the `pc1_2.txt` file.

Run these steps using the following command:

`java -Xmx10g -Xms10g -jar eqtl-mapping-pipeline.jar --mode normalize --in traitfile --out {outdir} --sampleInclude {includeFile} --qqnorm --logtransform --centerscale --adjustcovariates --cov {covariatefile} --adjustPCA --maxnrpcaremoved 0 --stepsizepcaremoval 0 2>&1 | tee {outdir}/normalization.log`

For details on the covariate file [see this link](https://github.com/molgenis/systemsgenetics/wiki/File%20descriptions#phenotype-file-covariate-file). We want to use the PLINK MDS results as confounders for our analysis. Before you can use the PLINK MDS results you need to run this command: `awk '{print $2,$4,$5,$6,$7}' < plink.mds > plinkMds.txt`. 

Additionally, this file can be used for correcting the expression data for other confounders, for example pedigree structure or batch effects in the expression data. For that, just add the corresponding covariates to the columns of the file.

Please make sure that the sample names in this file correspond to the sample names in the expression data. 

:white_check_mark: Please upload your log file to the FTP server.

###Check your output
Running the general normalization procedure yields a number of files in the directory of your `traitfile`, or in the `outdir` if you specified one. The default procedure will generate file suffixes listed below. Suffixes will be appended in the default order as described above. Selecting multiple normalization methods will add multiple suffixes. Please do **not** remove or replace ANY intermediate files from this normalization step as they may be used in subsequent steps.
 

|Suffix|Description|
|----|-----------|
|**SampleSelection**|Data after selection of the samples.|
|**QuantileNormalized**|Quantile Normalized trait data.|
|**Log2Transformed**|Log2 transformed data.|
|**ProbesCentered**|Centered probes.|
|**SamplesZTransformed**|Z-transformed samples.|
|**CovariatesRemoved**|Expression data adjusted for covariates.|
|**PCAOverSamplesEigenvalues**|Eigenvalues created during eigenvalue decomposition of the expression sample correlation matrix (created from the Quantile Normalized, Log2 Transformed, Z-transformed data)|
|**PCAOverSamplesEigenvectors**|Eigenvectors created during eigenvalue decomposition of the expression sample correlation matrix (created from the Quantile Normalized, Log2 Transformed, Z-transformed data)|
|**PCAOverSamplesEigenvectorsTransposed**|Eigenvectors transposed|
|**PCAOverSamplesPrincipalComponents**|Principal Components describing the sample correlation matrix (created from the Quantile Normalized, Log2 Transformed, Z-transformed data)|

##Step 4 - MixupMapper
In our paper published in Bioinformatics ([Westra et al.: *MixupMapper: correcting sample mix-ups in genome-wide datasets increases power to detect small genetic effects*](http://bioinformatics.oxfordjournals.org/content/27/15/2104)) we have shown that sample mix-ups often occur in genetical genomics datasets (i.e. datasets with both genotype and gene expression data). Therefore, we developed a method called *MixupMapper*, which is implemented in the QTL Mapping Pipeline. This program performs the following steps:

1. A *cis*-eQTL analysis on the dataset:
    -	using a 250 kb window between the SNP and the mid-probe position
    -	performing 10 permutations to control the false discovery rate (FDR) at 0.05
2. Calculation of how well the expression data matches the genotype data. 
For details on this process please consult the paper. 

###Data checklist
1. Note down the full path to your TriTyper genotype data directory. We will refer to this directory as `genotypedir`. 
2. Determine the full path of the expression data produced in step 3, the file ending with `CovariatesRemoved.txt.gz`. We will refer to this path as `traitfile`. 
3. Locate your `annotationfile`. Also note down the `platformidentifier`, which is written in the first column of the `annotationfile`. Illumina HT12-V3: "GPL6947", Illumina HT12-V4: "GPL10558", Illumina HT12-V4 WG-DASL: "GPLGPL13938". Please contact us if the annotation file for your platform is missing.
4. (Optional) Locate your `genotypeexpressioncoupling` if you have such a file. You can also use this file to test specific combinations of genotype and expression individuals. 
5. Find a location on your hard drive to store the output. We will refer to this directory as `outputdir`.

###Commands to be issued

The *MixupMapper* analysis can be run using the following command:
`java -Xmx10g -Xms10g -XX:StringTableSize=319973 -jar eqtl-mapping-pipeline.jar --mode mixupmapper --in {genotypedir} --out {outdir} --inexp {traitfile} --inexpplatform {platformidentifier} --inexpannot {annotationfile} --snps {snpfile} (--testall) (--gte {genotypeexpressioncoupling}) 2>&1 | tee {outdir}/mixupmapping.log`

It is more efficient to test a subset of SNPs as testing a full 1000G imputed dataset will take a lot of time. To do this you can use [this snpfile](https://github.com/molgenis/systemsgenetics/raw/master/eqtl-mapping-pipeline/src/main/resources/cisSnps.txt.gz) and adding this flag: `--snps {snpfile}` (remember to use the full path).

If your genotypes and/or expression data includes more samples than those which are matched based on sample names, it is beneficial to test all possible combinations. This can be performed using the following command line switch `--testall`.

If you are running the software in a cluster environment, you can specify the number of threads to use (`nrthreads`) by appending the command above with the following command line switch `--threads nrthreads` (nrthreads should be an integer).

Note that the `--gte`, `--threads` and `--snps` flags are optional, `--gte` only applies if you are using a `genotypeexpressioncoupling` file.

###Check your output
*MixupMapper* is a two stage approach. Therefore the default procedure creates two directories in the `outdir` you specified: *cis*-eQTLs and MixupMapping. Both directories contain a different set of output files described below.

####*cis*-eQTLs directory
This directory contains output from a default *cis*-eQTL mapping approach. However, we are not interested in this folder, these files are only necessary to create the actual mixupmapping output which can be found in the MixupMapping directory.

####MixupMapping directory


|File|Description|
|----|-----------|
|Heatmap.pdf|This file contains a visualization of overall Z-scores per assessed pair of samples. The genotyped samples are plotted on the X-axis, and the expression samples are plotted on the Y-axis. The brightness of each box corresponds to the height of the overall Z-score, with lower values having brighter colours. Samples are sorted alphabetically on both axes.|
|BestMatchPerGenotype.txt|This file shows the best matching trait (i.e. expression) samples per genotype: the result matrix (MixupMapperScores.txt) is not symmetrical. Therefore scanning for the best sample per genotype may yield other results than scanning for the best sample per trait.|
|BestMatchPerTrait.txt|This file shows the best matching genotype sample per trait sample.|
|MixupMapperScores.txt|This file contains a matrix showing the scores per pair of samples (combinations of traits and genotypes). |

In the BestMatchPerGenotype.txt and BestMatchPerTrait.txt files, you can find the best matching trait sample for each genotyped sample and vice versa:

*   1st column = genotyped sample ID, or trait sample ID dependent on file chosen (see above)
*	2nd column = trait sample originally linked to genotype sample ID in column 1, or genotype sample originally linked with trait sample in column 1
*	3rd column = the MixupMapper Z-score for the link between the samples in column 1 and 2
*	4th column = best matching trait (for BestMatchPerGenotype.txt) or best matching genotype (for BestMatchPerTrait.txt)
*	5th column = the MixupMapper Z-score for the link between the samples in column 1 and 4
*	6th column = this column determines whether the best matching trait or genotype is identical to the sample found in column 2

**Example of BestMatchPerGenotype.txt**
<pre>
Trait   OriginalLinkedGenotype  OriginalLinkedGenotypeScore     BestMatchingGenotype    BestMatchingGenotypeScore       Mixup
Sample1		Sample1		-11.357			Sample1		-11.357	false
Sample2		Sample2		-15.232			Sample2		-15.232	false
Sample3		Sample3		-3.774			Sample4		-6.341	true
Sample4		Sample4		-3.892			Sample3		-12.263	true
</pre>

In this example there are two mix-ups indentified. If you don't have any mix-ups you are done, otherwise you need to resolve or remove these mix-ups. Please check [this](https://github.com/molgenis/systemsgenetics/wiki/Resolving-mixups) separate document for instructions on fixing mix-ups. 

Always rerun the sample Mix-up Mapper after removing or changing sample IDs and check if you actually fixed/removed mix-ups instead of creating more!

:white_check_mark: Please upload your logs file to the FTP server.

##Step 5 - Removing principal components
Prior to QTL mapping, you will need to remove the first 20 expression components to increase the power to detect *cis*- and *trans*-QTLs. 
As we have seen that some PCs explain genetic variation, we perform our analysis on data only adjusted for PCs which explain no genetic variation. To identify the PCs that have no genetic association, we perform a QTL mapping on the principal component eigenvector matrix (PCAOverSamplesEigenvectorsTransposed.txt.gz). We call PCs genetically associated when they have a FDR of 0 (thus selecting significantly affected components only). 

###Data checklist
1. Note down the full path to your TriTyper genotype data directory, created in [step 2](#step-2---preparation-of-genotype-data). We will refer to this directory as `genotypedir`. 
2. Determine the full path of the expression data you want to use, the file created in [step 3](#step-3---expression-data-normalization) before PC correction. The file name ends with "*.CovariatesRemoved.txt.gz". 
3. (Optional) Locate your `genotypeexpressioncoupling` if you have such a file. You can also use this file to test specific combinations of genotype and expression individuals. 
4. Find a location on your hard drive to store the output. We will refer to this directory as `outputdir`.

As with *MixupMapper*, SNPs will only be tested with a minor allele frequency of > 0.05, a Hardy-Weinberg P-value > 0.001 and a call-rate > 0.95. Examples of these files can be found here: [resources](https://github.com/molgenis/systemsgenetics/raw/master/eqtl-mapping-pipeline/src/main/resources)

:exclamation: **Important:** We fixed a bug which caused an error during this step. Please make sure that you use at least version 1.2.4B of the QTL mapping pipeline, if necessary please download the new version from the locations mentioned in chapter 1.

###Commands to be issued
Use the following command to run the mapping on the eigenvectors and to subsequently remove the PCs which are not under genetic control:

`java -Xmx20g -Xms20g -XX:StringTableSize=10000019 -XX:MaxPermSize=512m -jar eqtl-mapping-pipeline.jar --metamode nongeneticPcaCorrection --in {TriTyper location}  --inexp {traitfile} --gte {gtefile} --out {outdir} --adjustPCA --stepsizepcaremoval 20 --maxnrpcaremoved 20 --nreqtls 500000 2>&1 | tee {outdir}/removeExpressionComponents.log`

Note that the `--gte` switch is required for this step so you do need `genotypeexpressioncoupling` file. Please make sure any sample mixups are resolved in this file. If the sample identifiers in your expression and genotype data are identical you can simple create one using the command below.

`awk 'BEGIN {OFS="\t"}{print $1,$1}' < Individuals.txt > gte.txt`

:white_check_mark: Please upload your log file to the FTP server.

###Check your output
After running the nongeneticPcaCorrection command, the `outdir` will contain the output of a full QTL mapping on the eigenvectors for your dataset. At the location of your input expression data the program has written a new PC corrected expression file, which was corrected for all components but the ones under genetic control (FDR 0). So if the process has finished succesfully there should be a new file which ends with `20PCAsOverSamplesRemoved-GeneticVectorsNotRemoved.txt.gz`. This is the `traitfile` which will be used in the subsequent *cis*-QTL mapping.

##Step 6 - Performing the cis-eQTL analysis

:exclamation: **Please note the following**
* For the steps below make sure to use version **1.2.4D** of the eQTL mapping software.
* We have updated the probe mapping files, please use the files starting with: **ProbeAnnotation6** for HT12v3 and **ProbeAnnotation7** for HT12v4 and HT12-v4 WG-DASL. These files can be downloaded from the FTP server. There is no need to redo previous steps. However, please make sure you use the same file for the cis-eQTL mapping and the SNP-in-Probe detection.

The *cis*-QTL mapping can be performed using a single command. Standard settings for the *cis*-eQTL mapping are: HWEP > 0.0001, MAF > 0.01, and Call Rate > 0.95. For *cis*-eQTL mapping, the maximum distance between the SNP and the middle of the probe is 1,000,000 bp. To control for multiple testing, we perform 10 permutations, thereby shuffling sample labels to calculate the false discovery rate (FDR) controlled at 0.05.

###Data checklist
1. Note down the full path to your TriTyper genotype data directory, created in [step 2](#step-2---preparation-of-genotype-data). We will refer to this directory as `genotypedir`. 
2. Determine the full path of the trait data you want to use, created in [step 5](#step-5---removing-principal-components). We will refer to this path as `traitfile`. 
3. Locate your expression probe annotation file: `annotationfile`. Also note down the `platformidentifier`. Illumina HT12-V3: "GPL6947", Illumina HT12-V4: "GPL10558", Illumina HT12-V4 WG-DASL: "GPLGPL13938". Please contact us if the annotation file for your platform is missing.
4. (Optional) Locate your `genotypeexpressioncoupling` if you have such a file. You can also use this file to test specific combinations of genotype and expression individuals. 
5. Find a location on your hard drive to store the output. We will refer to this directory as `outputdir`.

###Commands to be issued

The command needed to be issued for this *cis*-QTL analysis:

`java -jar -Xmx40g -Xms20g -XX:StringTableSize=10000019 -XX:MaxPermSize=512m eqtl-mapping-pipeline.jar --mode metaqtl --in {genotypedir} --out {outdir} --inexp traitfile --inexpplatform {platformidentifier} --inexpannot {annotationfile} --cis --binary --perm 10 --maf 0.01 2>&1 | tee cisEQtlMapping.log`

If you are running the software in a cluster or a multithreaded environment, you can specify the number of threads to use (`nrthreads`) by appending the command above with the following command line switch `--threads nrthreads` (nrthreads should be an integer).

Note that you should apply the `--gte` switch if you are using a `genotypeexpressioncoupling` file.

### QTL Mapping output - Binary mode
This section describes the binary output files generated using the `--binary` command line switch.

|File|Description|
|-----|----------|
|Dataset.dat|Zscore matrix for the data analysis.|
|Dataset-ColNames.txt.gz|Column names for the Zscore matrix.|
|Dataset-RowNames.txt.gz|Row names for the Zscore matrix.|
|Dataset-PermutationRound-n.dat|Zscore matrix for the permuted data analysis|
|Dataset-PermutationRound-n-ColNames.txt|Column names for the permuted Zscore matrix.|
|Dataset-PermutationRound-n-RowNames.txt|Row names for the permuted Zscore matrix.|
|excludedSNPsBySNPFilter.txt.gz|SNPs excluded by the user.|
|excludedSNPsBySNPProbeCombinationFilter.txt.gz|The file with no gene expression probes located within 250.000bp of this SNP position.|
|ProbeQCLog.txt.gz|List of probes excluded from analysis.|
|SNPQCLog.txt.gz|QC information for all tested SNPs, including MAF, HWE-pvalue and call-rate (which is always 1.0 for imputed SNPs).|
|UsedSettings.txt|The settings used for the eQTL mapping.|
|cisEQtlMapping.log|Log file of the mapping.|

:white_check_mark: Please upload all the above mentioned result files

###Checking SNPs with proxies within a probe
To make sure that you can later validate that an eQTL is not an artefact of proxy SNPs within the probe binding region we run the script below. The validCombinations file contains all SNP-probe combinations that are safe to analyse. Make sure you use the same mappingfile for the SNP-in-Probe detection and the cis-eQTL mapping!

`java -jar -Xmx10g -Xms10g eqtl-mapping-pipeline.jar --metamode determineSnpProbList -dp 0.2 -r 0.2 -ri {genotypedir} -rt TRITYPER -pm 1 -ws 1000000 -i {annotationfile} -o {outdir}/validCombinations.txt 2>&1 | tee validCombinations.log`

:white_check_mark: Please upload the validCombinations file and the log file.

###Cis-eQTL mapping completed

:tada: You are done with the cis-eQTL analysis. Please drop a mail to patrickdeelen@gmail.com when your uploads are completed

##Step 7 - Performing the trans-eQTL analysis
:construction: Step 7 will be available once step 6 is finished for all datasets.

<!--- here are some pieces to use later on --->
<!--- In a single command, the trans-eQTL mapping can be performed. Standard settings for the *trans*-eQTL mapping are: HWEP > 0.0001, MAF > 0.01, and Call Rate > 0.95. For *trans*-eQTL mapping, the minimum distance between the SNP and the middle of the probe equals 5,000,000bp. To control for multiple testing, we perform 10 permutations, thereby shuffling sample labels, to calculate the false discovery rate (FDR) at 0.05.  step 7 (Optional) We have found that removing *cis* effects greatly enhances the power to detect *trans* effects. Consequently, our software provides a way to correct your `traitfile` data for *cis* effects. Note down the full path of the file containing the *cis*-QTL effects to be removed. We will refer to this file as `qtlfile`. The format of this file is identical to the [QTL file](https://github.com/molgenis/systemsgenetics/wiki/MeQTL-mapping-documentation#qtl-file). 
    - **Note:** Removing QTL effects only properly works on imputed genotype data. The program will not remove QTL effects when imputation dosages are not available.

If you want to remove QTL effects before your analysis, append the command with `--reqressouteqtls qtlfile`.
-->