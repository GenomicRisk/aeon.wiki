The `example` directory contains example trio input data taken from 1000 Genomes in the file `g1k_trio_ASW.bcf`, as well as corresponding output data. Once you have set up aeon on your machine (see [README.md](https://github.com/GenomicRisk/aeon) in the GitHub), you can run the example data yourself and compare your results:
```
aeon example/g1k_trio_ASW.bcf --visualisation --inheritance  -o ASW_example
```
This command includes:
- `example/g1k_trio_ASW.bcf`: the path to the input BCF file
- `--visualisation` flag: tells AEon to produce PCA plots for visualising the results
- `--inheritance` flag: tells AEon to plot all the input samples on the same figure, rather than producing one PCA plot per sample
- `-o` flag: followed by the desired output prefix, in this case "ASW_example"

This should produce 3 files: `ASW_example_ae.csv`, `ASW_example_ae_stats.csv` and `ASW_example_PCA_plot.png`.

Looking in `ASW_example_ae.csv`, you will notice that the majority of the estimated ancestry (0.6-0.7) is assigned to the ASW (African Ancestry in Southwest US) population. The remainder is split amongst the other populations within the AFR superpopulation. This reflects the heterogeneity within and overlap between African populations. By examining the plots in `ASW_example_PCA_plot.png`, you can see how the trio is located amongst the mint green ASW samples, with some samples in different shades of green (other African populations) in the vicinity.

Note: Since this example data is from 1000 Genomes, the parent samples were used as part of the reference set to calculate the allele frequencies provided in refs/g1k_allele_freqs.txt. However, the child sample was not used for calculating AFs, as only the 2504 unrelated individuals from the 1000 Genomes dataset were selected.