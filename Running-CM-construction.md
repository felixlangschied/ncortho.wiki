## Data type Overview

* Genomic sequence in FASTA format (e.g "genomic.fna" from RefSeq or "dna.toplevel.fa" from Ensembl)
* Genome annotation in GFF3 format (e.g. "genomic.gff" from RefSeq or ".gff3" from Ensembl)
* Pairwise orthologs of all proteins between the reference and each core species
* Tab separated file containing the position and sequence of each 
miRNA for which a model should be constructed

## Pairwise orthologs
When preparing your input data, you will need one pairwise ortholog file per core species you are using. These pairwise orthologs files should:
* be Tab separated
* have orthologs of the **reference** species in the **first** column
* have orthologs of the **core** species in the **second** column

Example:
```
#H_sapiens	G_gorilla	type	group
HUMAN00001	GORGO02140	1:1	604910
HUMAN00008	GORGO02141	1:1	995108
HUMAN00023	GORGO02142	1:1	807473
HUMAN00028	GORGO02144	1:1	978496
```
An easy way to obtain this data is by using the [OMA Genome Pair View](https://omabrowser.org/oma/genomePW/). If your reference/core species set contains taxa that are not part of the OMA database, you might want to use [OMA standalone](https://omabrowser.org/standalone/) or another ortholog detection tool of your choice.

It is important to remember however, that the IDs in the pairwise orthologs file need to have a **matching ID type** in the GFF3 file you are using! (Hint: ncOrtho will only read lines in the GFF3 file that have the keyword "gene" in the second column) 

## Reference miRNAs

Information about all reference miRNAs has to be supplied in a single Tab separated file with 7 columns:
1. Unique miRNA id
2. Contig/Chromosome id (needs to match the one in the reference GFF file!)
3. Start
4. Stop
5. Strand (+ or -)
6. pre-miRNA sequence
7. mature miRNA sequence (no features that use the mature sequence are as of yet implemented. Therefore this column can be filled with a placeholder like "NA" or "None")

Example:
```
hsa-mir-552	NC_000001.11	34669599	34669694	-	AACCAUUCAAAUAUACCACAGUUUGUUUAACCUUUUGCCUGUUGGUUGAAGAUGCCUUUCAACAGGUGACUGGUUAGACAAACUGUGGUAUAUACA	NA
hsa-mir-30e	NC_000001.11	40754355	40754446	+	GGGCAGUCUUUGCUACUGUAAACAUCCUUGACUGGAAGCUGUAAGGUGUUCAGAGGAGCUUUCAGUCGGAUGUUUACAGCGGCAGGCUGCCA	NA
hsa-mir-30c-1	NC_000001.11	40757284	40757372	+	ACCAUGCUGUAGUGUGUGUAAACAUCCUACACUCUCAGCUGUGAGCUCAAGGUGGCUGGGAGAGGGUUGUUUACUCCUUCUGCCAUGGA	NA
hsa-mir-6733	NC_000001.11	43171652	43171712	-	GUGCUUGGGAAAGACAAACUCAGAGUUCCCUUCUUGUGAGCUCAGUGUCUGGAUUUCCUAG	NA
```
You can retrieve this information from popular databases like [miRBase](http://www.mirbase.org/).

## Parameters file

To provide better readability and a more user-friendly input, ncOrtho will read the paths to the various input files from a parameter file in [YAML](https://yaml.org/) format. Before each analysis, modify the [example file](ncOrtho/nc_coreset/example_parameters.yaml) to match your species of interest and supply paths to appropriate files on your local system.

Example file:
```
---
type: reference
name: Homo_sapiens
genome: </path/to/GCF_000001405.39_genomic.fna>
annotation: </path/to/GCF_000001405.39_genomic.gff>
---
type: core
name: Gorilla_gorilla
genome: </path/to/GCF_008122165.1_genomic.fna>
annotation: </path/to/GCF_008122165.1_genomic.gff>
orthologs: </path/to/oma/PairwiseOrthologs/Homo_sapiens_rep-Gorilla_gorilla_rep.txt>
---
type: core
name: Macaca_mulatta
genome: </path/to/GCF_003339765.1_genomic.fna>
annotation: </path/to/GCF_003339765.1_genomic.gff>
orthologs: </path/to/oma/PairwiseOrthologs/Homo_sapiens_rep-Macaca_mulatta_rep.txt>
---
type: core
name: Nomascus_leucogenys
genome: </path/to/GCF_006542625.1_genomic.fna>
annotation: </path/to/GCF_006542625.1_genomic.gff>
orthologs: </path/to/oma/PairwiseOrthologs/Homo_sapiens_rep-Nomascus_leucogenys_rep.txt>
---
type: core
name: Pongo_abelii
genome: </path/to/GCF_002880775.1_genomic.fna>
annotation: </path/to/GCF_002880775.1_genomic.gff>
orthologs: </path/to/oma/PairwiseOrthologs/Homo_sapiens_rep-Pongo_abelii_rep.txt>
```


## Quick Start
```
python nc_coreset.py -p <parameters.yaml> -n <mirnas.tsv> -o <outdir>
```

## Full help text:
```

###########################################
###                                     ###
###   ncOrtho - core set construction   ###
###                                     ###
###########################################

usage: coreset.py [-h] -p <path> -n <path> -o <path> [--threads [int]] [--mgi [int]] [--dust [yes/no]] [--create_model [yes/no]] [--idtype [str]]

Build Covariance models of reference miRNAs from core set of orthologs.

Required Arguments:
  -p <path>, --parameters <path>
                        Path to the parameters file in yaml format
  -n <path>, --ncrna <path>
                        Path to tab separated file of reference miRNAs information
  -o <path>, --output <path>
                        Path for the output folder

Optional Arguments:
  --threads [int]       Number of CPU cores to use (Default: All available)
  --mgi [int]           Maximum number of gene insertions in the core species (Default: 3)
  --dust [yes/no]       Use BLASTn dust filter. Will not build models from repeat regions. (Default: yes)
  --create_model [yes/no]
                        set to "no" if you only want to create the alignment. (Default: yes)
  --idtype [str]        Choose the ID in the reference gff file that is compared to the IDs in the pairwise orthologs file (default:ID) Options: ID, Name, GeneID, gene_id
```