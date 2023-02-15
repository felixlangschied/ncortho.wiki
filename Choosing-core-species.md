Core species should be selected to maximize phylogenetic diversity while maintaining high levels of conserved microsynteny between the reference species and each respective core species.

The `ncCheck` package can be used to estimate the level of conserved microsynteny between species given a set of pairwise orthologs (in a format described in [Input Data](https://github.com/felixlangschied/ncortho/wiki/Input-Data)). You can find an example for the parameters file [here](https://github.com/felixlangschied/ncortho/blob/master/ncOrtho/check/example_files/synteny_check.yaml).

```
ncCreate -p <parameters.yaml> -n <mirnas.tsv> -o <outdir>
```

`ncCheck` will create two plots: one that shows the number of pairwise orthologs per species and one that shows the number of conserved anchors in a distance k of each protein coding gene in the reference species:

[[https://github.com/felixlangschied/ncortho/blob/master/ncOrtho/check/example_files/ortholog_distribution.png|width=400px]]
[[https://github.com/felixlangschied/ncortho/blob/master/ncOrtho/check/example_files/anchor_conservation.png]]

