# Inputs

To see all possible input options, run python aeon.py -h:
```sh
(my_env)$ python aeon.py -h
usage: aeon.py [-h] [-a ALLELE_FREQS] [--population_labels POPULATION_LABELS] [-o OUT] [-v] [--inheritance] [--no_visualisation] vcffile

Predict population memberships given a VCF with input samples and known population allele frequencies. Note: any variants present in AF file
not present in the VCF will be imputed for all samples as homozygous reference.

positional arguments:
  vcffile               Input VCF (or VCF.GZ or BCF. Compressed files must be indexed.)

options:
  -h, --help            show this help message and exit
  -a ALLELE_FREQS, --allele_freqs ALLELE_FREQS
                        Tab-delimited file containing allele frequencies for each population with one variant per line, and the header line
                        CHROM START STOP VAR_ID POP1 [POP2 ...]
  --population_labels POPULATION_LABELS
                        Tab-delimited file listing populations in allele_freqs file and their corresponding superpopulation, and the header
                        line: Superpopulation Population
  -o OUT, --out OUT     PREFIX for output files. Default is to capture all chars of input filename before the first underscore e.g.
                        500-x01_variants_file.vcf -> 500-x01
  -t THREADS, --threads THREADS
                        Number of threads for estimation step
  -v, --verbose         Run in verbose mode (prints INFO level logs to stderr as well as WARNINGs)
  --inheritance         Run in inheritance mode - all samples from VCF will be plotted/visualised together. Note: only works for <=10 samples.
  --visualisation       Output PCA visualisation files.
```

## Required input
AEon estimates fractional population membership for individuals based on their genotype calls and a population-specific allele frequency (AF) reference. As such, the tool at its most basic requires 2 things:
- An indexed BCF/VCF.GZ file containing genotypes for all samples you wish to test
- A reference AF file to compare the samples against (default or user-supplied).

AEon uses a default reference AF file based on the 1000 Genomes Project if no other reference is specified, meaning that the **only required input is your sample BCF**. _However, you may need to adjust the reference AF file to suit your data:_
- If your VCF does not cover all regions of the genome (e.g. you only have exome data, or you are testing on a subset of loci), you will need to subset the reference AF file to your regions of coverage. See [Subsetting the reference AF file](https://github.com/GenomicRisk/aeon/wiki/The-Reference-Allele-Frequency-File#subsetting-the-reference-af-file) for details.
- If you want to estimate genetic ancestry derived from populations outside the 1000 Genomes Project (and have the data available), you can augment the default reference AF file or replace it with your own file in the required format. See [Extending to New Populations](https://github.com/GenomicRisk/aeon/wiki/The-Reference-Allele-Frequency-File#extending-to-new-populations) for details.

## Optional variables
- `-o PREFIX`: Prefix for output files. The default is to capture all chars of the input filename before the first underscore e.g. 500-x01_variants_file.vcf -> 500-x01.
- `-t THREADS`: Number of threads for estimation step. Default is 3.
- `-v, --verbose`: Prints INFO level logs to stderr as well as WARNINGs. This will tell you if any of your samples had genotypes imputed as homozygous reference due to missing values. (This information is also available in the `ae_stats.csv` output file).
- `--visualisation`: Output visualisation files, which plot each sample in 3-dimensional PC space with respect to the reference 1000 Genome Project samples for comparison.
- `--inheritance`: Run in inheritance mode - all samples from the input VCF will be plotted/visualised together (assuming flag `--visualisation` is also used). Note that this only works for <=10 samples.
- `-a ALLELE_FREQS`: Provide your own reference allele frequency file (as mentioned above).
- `--population_labels POP_LABEL_FILE`: Provide a file listing the corresponding superpopulation for each population in the AF file. You only need to touch this if you are using your own reference AF file containing new populations - AEon will use `refs/pop2super.txt` by default.

# Outputs
## ae.csv file

AEon provides estimated ancestry fractions per population rounded to 2 decimal places. For each sample, the fractions across all populations should sum to 1 - however this sum may be slightly off due to rounding error. This fractional output enables AEon to model admixture. From analysis on trio (mother/father/child) data:

- score > 0.1    -> significant
- 0.05 < score < 0.1  -> likely significant
- score < 0.05   -> likely insignificant
- score < 0.02   -> noise

It is important to bear in mind that ancestral populations are not completely isolated from each other - some populations are more closely related to each other than others due to their historical geographic context. This population structure is partially modelled by grouping into _superpopulations_. The `ae.csv` file records which superpopulation each population belongs to, to assist interpretation. Some guidelines:

- Superpopulation estimates are more robust, as superpopulations are more easily separated than populations. A superpopulation score > 0.1 is likely significant, even if population-level resolution is ambiguous.
- If your sample scores highly for EUR populations and has a very small fraction of ancestry assigned to either CLM or PUR, treat the AMR estimate with caution. This is due to the admixed nature of Latino/Admixed-American populations in the 1000 Genomes reference (see [reference populations](https://github.com/GenomicRisk/aeon/wiki/The-Reference-Allele-Frequency-File#reference-populations)).

## ae_sample_stats.csv file

This output file provides some basic information about how samples were processed. For each sample, it provides the following information:

- The **PC1**, **PC2** and **PC3** values calculated from the genotype vector, used to plot the sample against reference populations
- **FractionLociImputed:** Number of ancestry-informative loci without a record present in the input VCF, divided by 128097. All such loci are imputed as reference. This fraction should be the same for all samples in a VCF.
- **FractionLociNonCalled:** Number of ancestry-informative alleles with a record present in the input VCF, but non-called genotype, divided by 2\*128097. This often happens if you have merged multiple VCFs where one file contains a variant absent in the other file. All such loci are imputed as reference. This fraction will likely differ across samples in a VCF.
- **NumberMultiAllelic:** Number of ancestry-informative loci with a different variant allele from the one listed in the allele frequency file. All non-reference values are compressed to 1.
- **LossPerLoci:** Measure of model 'loss' (as returned by `pyro.infer.SVI().step()`) divided by number of loci.

## Visualisation

To help visualise the distribution of ancestral populations, Principal Component Analysis was performed on the variant allele frequencies provided in `refs/g1k_allele_freqs.txt`. If you use the flag `--visualisation`, AEon will return one `.png` file per sample in your input VCF, plotting each sample against a backdrop of all the reference samples projected onto the top 3 principal components (PCs). The figure is composed of 3 plots, showing 2 dimensions at a time - PC1 vs PC2 in the top left, PC3 vs PC2 in the top right, and PC1 vs PC3 in the bottom left. The output for each sample will be saved to `sampleName_PCA_plot.png`.

If your VCF file contains related samples (e.g. parents and child), you can optionally add the `--inheritance` flag, which will plot all input samples on the same figure. In this case, the output file will be named according to the specified output file prefix. The `--inheritance` flag can be used with up to 10 samples in the input file, beyond which the tool will revert to a single plot per sample to avoid cluttered, difficult-to-read plots.

This visualisation can assist with interpretation of unusual cases. It is particularly interesting to observe that cases with admixture are very poorly characterised by PCA, often appearing on the plot outside the known population clusters and closest to an unrelated 'in-between' cluster.

Note that if you use a modified allele frequency file that contains different populations from the default file, this will NOT be reflected in the output plots. Each circular point in the output visualisation represents a sample from the 1000 Genomes dataset, whose coordinates have been pre-computed based on their genotype, NOT generated from the input allele frequency file.

# Example Usage

### For a generic single- or multi-sample VCF from WGS data:
```sh
$ aeon sample_variants.bcf -o my_output --visualisation
```
Output:
```
my_output_ae.csv
my_output_ae_stats.csv
sample1_PCA_plot.png
[sample2_PCA_plot.png ...]
```

### For a region-bound VCF: (e.g. data generated from WES)

If your VCF does not cover the whole genome, e.g. the data was generated with Whole Exome Sequencing, you will want to subset the reference AF file to your regions of coverage. Using a bed file containing your regions of interest, you can easily do this using bedtools (tested with bedtools v2.31.0; installation instructions [here](https://bedtools.readthedocs.io/en/latest/content/installation.html)) and the following command:
```
(my_env) $ bedtools intersect -a refs/g1k_allele_freqs.txt -b regions.bed -header > intersected_AFs.txt
(my_env) $ aeon sample_variants.bcf -o my_output -a intersected_AFs.txt
```

### For a duo/trio/multi-sample VCF:
You can choose to visualise all of your samples on the same PCA plot. This works for up to 10 samples.
```
$ aeon sample_variants.bcf -o my_output --inheritance --visualisation
```
### Without a specified output file prefix (use with caution):

It is possible not to specify an output file prefix. All characters before the first _ in the input VCF filename will be used as a prefix.
```
$ aeon prefix_example_sample_variants.bcf --visualisation
```
Output:
```
prefix_ae.csv
prefix_ae_stats.csv
sample1_PCA_plot.png
[sample2_PCA_plot.png ...]
```
### With an alternative reference AF file:
```
$ aeon sample_variants.bcf -a reference_afs.txt --population_labels pops_table.txt -o my_output
```
See [Extending to New Populations](https://github.com/GenomicRisk/aeon/wiki/The-Reference-Allele-Frequency-File#extending-to-new-populations) for information regarding the format of reference_afs.txt and pops_table.txt.