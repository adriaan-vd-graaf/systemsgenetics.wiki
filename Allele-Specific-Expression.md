Allele Specific Expression (ASE) mapping using the read count field in a VCF file. Can either use the genotypes in the same VCF file to select the heterozygous samples for a variant or use a secondary genotype file with high quality genotype calls. 

## Options

###Basic commands

| Short | Long           | Description                                 |
|-------|----------------|---------------------------------------------|
| -i    | --input        | Paths to one or more vcf.gz files or folders with each per chr 1 vcf.gz file. Tabix file must be present |
| -l    | --inputList    | One or more text files with on each line a path to a vcf.gz file or a folder with per chr 1 vcf.gz file. Tabix file must be present. Can be combined with --input |
| -g    | --genotypes    | The path to the reference genotypes. These genotypes will be used to determine if a sample is hetrozygous |
| -G    | --genotypesType | The input data type. If not defined will attempt to automatically select the first matching dataset on the specified path (see inputeType options below) |
| -sc   | --sampleCoupling | Tab separated file with column 1 sample ID and column 2 sample ID in reference  genotype data, no header. If only contains a mapping for a subset of samples the original identifier in the reference is used
| -o    | --output        | Path to output folder |

###Fine tunning ASE

| Short | Long           | Description                                 |
|-------|----------------|---------------------------------------------|
| -m    | --maxReads     | Maximum number of total reads               |
| -p    | --minAllelePercentage | Min percentage of read per allele. Default 0. Can be used in combination --minAlleleReads |
| -r    | --minReads     | Min number total reads for genotype |
| -s    | --minNumSamples | Min number of samples per ASE effect |

###Other options
| Short | Long           | Description                                 |
|-------|----------------|---------------------------------------------|
| -f    | --gtf          | Optional .gtf file for annotations of ASE effects. Must be grouped by chromosome |
| -t    | --threads      | Maximum number of threads to start for parallel reading of multiple VCF files. Defaults to number of cores. |
| -d    | --debug        | Activate debug mode. This will result in a more verbose log file |