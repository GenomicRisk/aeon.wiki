Welcome to the AEon wiki! Here you will find detailed instructions on how to run the tool and some background information to help you interpret the output.

- [Usage](https://github.com/GenomicRisk/aeon/wiki/Usage)
	- a quick run-down of inputs and output, and some example usage
- [The Reference Allele Frequency File](https://github.com/GenomicRisk/aeon/wiki/The-Reference-Allele-Frequency-File)
	- all the info on what is in the default reference file and how to customise it for your data
- [Underlying model](https://github.com/GenomicRisk/aeon/wiki/Underlying-Model)
	- an outline of the underlying model, including model assumptions
- [Tutorial: Running on example data](https://github.com/GenomicRisk/aeon/wiki/Tutorial:-Running-on-the-example-data)
	- A brief walk-through of running AEon on the provided example data
- [Tutorial: Adding Populations](https://github.com/GenomicRisk/aeon/wiki/Tutorial:-Adding-a-new-reference-population-from-VCF-reference-data)
	- a step-by-step guide for those who want to extend the reference file to include new populations
- [Frequently Asked Questions](https://github.com/GenomicRisk/aeon/wiki/Home#FAQs)

# FAQs

## Why are all my samples being predicted to have the exact same ancestry?
 Check your output `ae_stats.csv` file - most likely, the 'FractionLociImputed' column will be close to 1 for every sample!
 This usually happens when your input VCF file doesn't cover the whole genome. As a result, all of the marker loci in the default reference AF file that *aren't* present in your input are being imputed as homozygous reference, confounding the results. A sample with every loci imputed as homozygous reference will look something like this:
- AFR: 0.33, AMR: 0.11, EAS: 0.12, EUR: 0.35, SAS: 0.10

To avoid this confounding, follow the instructions on [how to subset the reference AF file](https://github.com/GenomicRisk/aeon/wiki/The-Reference-Allele-Frequency-File#subsetting-the-reference-af-file).

## How do I use a different reference set from the default G1K file?
See [Extending to New Populations](https://github.com/GenomicRisk/aeon/wiki/The-Reference-Allele-Frequency-File#extending-to-new-populations).

## Will AEon tell me if my sample isn't a good fit for one of the existing reference populations?
The short answer is no, with some caveats.
AEon’s underlying model relies on the data provided in its reference file to fit the best mixture of reference populations that can explain the input data. This setup is intended to allow users to interpret results within the context of known population health information. As a result, AEon will try to explain an individual's ancestry as best it can from the references it has.

However, if the ancestry of an individual differs significantly from all reference populations, **AEon is likely to show it as a high level of admixture** across three or more superpopulation groups. Care ought to be taken to distinguish such cases from true admixture. If you suspect your samples to have ancestry from unrepresented populations, our strong advice is to modify the reference file by adding allele frequencies relevant to your population of interest. We have found that adding allele frequencies calculated from as few as 5 individuals from a relevant population is sufficient for AEon to predict the corresponding ancestry in test samples (see the results for HGDP Oceanian samples in our preprint on [biorxiv](https://www.biorxiv.org/content/10.1101/2024.06.18.599246v2)).

## Why am I seeing low-level American ancestry predicted in my European samples?
The default reference allele frequency file is based on the 1000 Genomes Project populations. The American populations sampled by 1000 Genomes demonstrate some European admixture, in particular the Colombian (CLM) and Puerto Rican (PUR) populations. This is an accurate representation of these present-day population groups, but it does impact their use as reference samples. Since these admixed population samples were used to generate reference allele frequencies, AEon may assign small fractions of American ancestry to individuals with European genetic ancestry when using the default reference file. If your sample scores highly for EUR populations and has a very small fraction of ancestry (e.g. <=0.03) assigned to either CLM and/or PUR, treat the AMR estimate with caution. Visualisation can help in these cases.

If you are particularly concerned about filtering out such small fractions, you can update the reference file by replacing the data from the 1000 Genomes American populations with allele frequencies from another source, e.g. the HGDP American populations.