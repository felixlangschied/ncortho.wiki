## Overview
* **Required**:
  * [Covariance models](https://github.com/felixlangschied/ncortho/wiki/Search-Input#covariance-models)
  * Reference miRNAs
  * Query Genome
  * Reference Genome
* Optional:
  * 


## Covariance models

* Filename of model has to exactly match the identifier in the Tab separated miRNA input file
* Covariance model file has to have the ending ".cm" 

## Full help text

```

#########################################################
###                                                   ###
###   ncOrtho - ortholog search for non-coding RNAs   ###
###                                                   ###
#########################################################

usage: ncortho.py [-h] -m <path> -n <path> -o <path> -q <.fa> -r <.fa> [--queryname [str]] [--cpu [int]] [--cm_cutoff [float]] [--minlength [float]] [--heuristic [True/False]]
                  [--heur_blast_evalue [float]] [--heur_blast_length [float]] [--cleanup [True/False]] [--refblast [<path>]] [--queryblast [<path>]] [--maxcmhits [int]] [--dust [yes/no]]
                  [--checkCoorthologsRef [True/False]]

Find orthologs of reference miRNAs in the genome of a query species.

Required Arguments:
  -m <path>, --models <path>
                        Path to directory containing covariance models (.cm)
  -n <path>, --ncrna <path>
                        Path to Tab separated file with information about the reference miRNAs
  -o <path>, --output <path>
                        Path to the output directory
  -q <.fa>, --query <.fa>
                        Path to query genome in FASTA format
  -r <.fa>, --reference <.fa>
                        Path to reference genome in FASTA format

Optional Arguments:
  --queryname [str]     Name for the output directory (Use this if you run ncOrtho for multiple taxa whose genome file has the same name)
  --cpu [int]           number of cpu cores ncOrtho should use
  --cm_cutoff [float]   cmsearch bit score cutoff
  --minlength [float]   CMsearch hit in the query species must have at least the length of this value times the length of the refernce pre-miRNA
  --heuristic [True/False]
                        Perform a BLAST search of the reference miRNA in the query genome to identify candidate regions for the CMsearch. Majorly improves speed. (Default: True)
  --heur_blast_evalue [float]
                        Evalue filter for the BLASTn search that determines candidate regions for the CMsearch when running ncOrtho in heuristic mode. (Default: 0.5) (Set to 10 to turn off)
  --heur_blast_length [float]
                        Length cutoff relative to the refernce pre-miRNA length for the BLASTn search that determines candidate regions for the CMsearch when running ncOrtho in heuristic mode.
                        (Default: 0.5) (Set to 0 to turn off)
  --cleanup [True/False]
                        Cleanup temporary files (Default: True)
  --refblast [<path>]   Path to BLASTdb of the reference species
  --queryblast [<path>]
                        Path to BLASTdb of the query species
  --maxcmhits [int]     Maximum number of cmsearch hits to examine. Decreases runtime significantly if reference miRNA in genomic repeat region (Default: 50). Set to empty variable to disable (i.e.
                        --maxcmhits="")

```