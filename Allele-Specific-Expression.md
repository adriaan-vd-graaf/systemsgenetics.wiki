Allele Specific Expression (ASE) mapping using the read count field in a VCF file. Can either use the genotypes in the same VCF file to select the heterozygous samples for a variant or use a secondary genotype file with high quality genotype calls. 

## Options

###Basic commands

| Short | Long           | Description                                 |
|-------|----------------|---------------------------------------------|
| -i    |--input         | Paths to one or more vcf.gz files or folders with each per chr 1 vcf.gz file. Tabix file must be present |
| -l    |--inputList     | One or more text files with on each line a path to a vcf.gz file or a folder with per chr 1 vcf.gz file. Tabix file must be present. Can be combined with --input |
| -g    | --genotypes    | The path to the reference genotypes. These genotypes will be used to determine if a sample is hetrozygous |
| -G    |--genotypesType | The input data type. If not defined will attempt to automatically select the first matching dataset on the specified path (see inputeType options below) |

###Fine tunning ASE
| Short | Long           | Description                                 |
|-------|----------------|---------------------------------------------|
| -m    | --maxReads     | Maximum number of total reads               |

