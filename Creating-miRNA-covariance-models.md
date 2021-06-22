# Choosing core species

# Input data

* Genomic sequence in FASTA format (e.g "genomic.fna" from RefSeq or "dna.toplevel.fa" from Ensembl)
* Genome annotation in GFF3 format (e.g. "genomic.gff" from RefSeq or ".gff3" from Ensembl)
* Pairwise orthologs of all proteins between the reference and each core species
* Tab separated file containing the position and sequence of each 
miRNA for which a model should be constructed

### Pairwise orthologs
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

### Reference miRNAs



### Parameters file

# Running nc_coreset
Full help text:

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