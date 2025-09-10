Aeon is based on probabilistic model, whereby population membership fractions _p_ are estimated from a sample's genotype _G_ given a data likelihood model _Pr(G|p)_.

Assume an individual _i_ is genotyped at each of _n_ unlinked biallelic autosomal loci to give a vector of alt allele dosages _di_ where _di,j_ ∈ {0, 1, 2}. _di,j_ is sampled on two draws from a binomial distribution with probabilities depending on the genotype _gi,j_ and variant allele frequencies Ak,j in each population _k_ ∈ 1..._m_. The best estimate for population membership fractions is then calculated using Maximum Likelihood Estimation on this model.

**Note that several assumptions are implicit in this model:**

- All contributing ancestral populations are represented in the input allele frequency matrix _A_
    - as such, if you expect a different population to significantly contribute to ancestry, use a modified AF file with the flag `-a`
- Loci are biallelic
    - see 'NumberMultiAllelic' column in your out_ae_stats.csv file to see if this assumption holds for your data. A small proportion of input loci that are multi-allelic is not likely to have a significant effect on the results.
- Loci are unlinked
    - The loci in the default AF file are selected to specifically adhere to this assumption. If you supply your own modified AF file with different loci, it is up to you to make sure they are unlinked.
- No missing values in input
    - Due to the compressed nature of VCF files, if a locus/variant from the AF file is missing from your input VCF, the tool assumes that all samples in the VCF are homozygous reference at this locus. The fraction of loci imputed as reference in this manner can be seen in the 'FractionLociImputed' column in your out_ae_stats.csv file. It is not uncommon to see a fraction between 0.4-0.5 if your input does not include rows that are homozygous reference.
    - If you DO NOT WANT this behaviour (e.g. you have only sequenced specific regions of the genome like exons, and don't want all introns to be imputed as reference!), you will need to [subset the AF file](https://github.com/GenomicRisk/aeon/wiki/The-Reference-Allele-Frequency-File#subsetting-the-reference-af-file) for the desired regions using bedtools and run aeon with this subsetted AF file. Note that using a subset of loci provides less information to the tool, resulting in a faster running time but less accurate predictions.