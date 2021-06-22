## Choosing core species

## Input data

### Pairwise orthologs

### Reference miRNAs

### Running nc_coreset

```
###########################################
###                                     ###
###   ncOrtho - core set construction   ###
###                                     ###
###########################################

usage: python nc_coreset.py [-h] [-p <path>] [-n <path>] [-o <path>] [--threads [int]] [--mgi [int]] [--dust [yes/no]] [--create_model [yes/no]] [--idtype [str]]

core set construction

optional arguments:
  -h, --help            show this help message and exit
  -p <path>, --parameters <path>
                        Path to the parameters file in yaml format
  -n <path>, --ncrna <path>
                        Path to tab separated file of reference miRNA
  -o <path>, --output <path>
                        path for the output folder
  --threads [int]       number of CPU cores to use
  --mgi [int]           maximum number of gene insertions
  --dust [yes/no]       Use BLASTn dust filter. Decreases number of models created but improves runtime and possibly specificity
  --create_model [yes/no]
                        set to "no" if you only want to create the alignment
  --idtype [str]        Choose the ID in the reference gff file that is compared to the IDs in the pairwise orthologs file (default:ID) Options: ID, Name, GeneID, gene_id
```

## Parameters file
