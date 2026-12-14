# VCF

Variant Call Format (VCF) was developed as part of the 1000 Genomes Project to standardize reporting of genetic variants.

## Standards

* REF/ALT bases are A, C, G, T, N (any nucleotide)
  * Conventionally upper-case, but [VCF v4.2 spec](https://samtools.github.io/hts-specs/VCFv4.2.pdf) states case-insensitive
* All SAMPLE values have a corresponding value (even if NULL) for all FORMAT values

## QUAL

**QUAL** - Phred Quality Score for the assertion made in ALT. 

* "How confident are we that this variant exists at this position?"
  * _**higher is better**_
* [Equation](https://samtools.github.io/hts-specs/VCFv4.2.pdf):

$$QUAL = -10 \log_{10} P(\text{call in ALT is wrong})$$

`QUAL` is the Phred score; the estimated probability that the call is wrong is $10^{-Q/10}$
* e.g. Q30 indicates a probability of error of 0.001
* NOTE - missing QUAL is `.` (255 is the SAM MAPQ sentinel for "not available", not a VCF QUAL value)

### QUAL Interpretation: gVCF vs. VCF

* **gVCF/single-sample VCF** - Confidence that a variant exist for that sample at that position?
* **Multi-sample VCF** - Confidence that at least one sample has a non-reference allele at that position?

### Multi-Sample VCF QUAL Merging

* If implementing merged QUAL, the simple and least error-prone for downstream would be to take the max like [bcftools](https://github.com/samtools/bcftools/issues/735)
* The correct way would be to re-implement GenotypeGVCFs, which considers the PL likelihoods AND priors on allele frequency to merge
* An incorrect way would be to consider each QUAL independent
  * Why this is bad is that it will rapidly inflate the QUAL scores, i.e. `combine_qual_scores`
    * E.g. QUALs of [60, 60, 60] will yield a QUAL score of 180, i.e. the QUALs add, so n samples -> n x QUAL

## FORMAT

### PL

**PL**, Phred-scaled likelihoods of the genotypes rounded to the closest integer (and otherwise defined precisely as the GL field) 
* Likelihood of the data observed given a genotype
* _**Lower is better**_
* [Equation](https://gatk.broadinstitute.org/hc/en-us/articles/360035890451-Calculation-of-PL-and-GQ-by-HaplotypeCaller-and-GenotypeGVCFs):

$$PL = -10 \log_{10} P(\text{Data} \mid \text{Genotype})$$


```
P(Data | AA) = 0.000001 -> 60
P(Data | AT) = 0.000100 -> 40
P(Data | TT) = 0.010000 -> 20
```

| Genotype | A/A | A/T | T/T |
|---|---|---|---|
| Raw PL | -10 * log10(0.000001) = 60 | -10 * log10(0.000100) = 40 | -10 * log10(0.010000) = 20 |
| Normalized PL (subtract min) | 40 | 20 | 0 |

The reported PL is normalized so the most likely genotype is 0 (here T/T)



### GL

GL : genotype likelihoods comprised of comma separated floating point log10-scaled likelihoods for all possible genotypes given the set of alleles defined in the REF and ALT fields.

* _**Higher (less negative) is better**_ - GL is log10-scaled, so the direction is the inverse of PL

* In presence of the GT field the same ploidy is expected and the canonical order is used; without GT field, diploidy is assumed. If A is the allele in REF and B,C,... are the alleles as ordered in ALT, the ordering of genotypes for the likelihoods is given by: F(j/k) = (k*(k+1)/2)+j. 

* In other words, for biallelic sites the ordering is: AA,AB,BB; for triallelic sites the ordering is: AA,AB,BB,AC,BC,CC, etc. For example: `GT:GL 0/1:-323.03,-99.29,-802.53` (Floats)

<!-- TODO: document PL values for more than 1 alternative allele -->

## Issues

See [The problems with the VCF model](https://lh3.github.io/2015/02/23/the-problems-with-the-vcf-model) 
* Edit-based representation: Variant call depends on the alignment, as in the same variant may have multiple representations
* Fitting multiple alleles into a VCF file

## gVCF

File containing records for all genomic sites whether or not that site is a variant, i.e. null/REF calls
* A record does NOT need to contain a variant to be present

**Genomic VCF, gVCF**
* KEY DIFFERENCE - Has records for all sites
* Same basic VCF format w/ "extra information", such as -
  * Accuracy estimation of HOM REF calls
* Why? Allows joint analysis of a cohort
  * E.g.
    * 1000 Genomes project, and then one more sample is added
    * Cohort of mother, father, and proband
* Advantages
  * Allows for joint analysis of a cohort
    * Different from all-sites VCF in that it uses HaplotypeCaller's built-in reference model to estimate confidence of a variant (e.g. being homozygous-reference)
* Description - stores sequencing information of variant & non-variant positions
* Represent genotype, annotation, & sites in the genome in a compact format

### GATK HaplotypeCaller GVCF Types

`-ERC <TYPE>`, ERC = emit-ref-confidence

| Option | `-ERC GVCF` | `-ERC BP_RESOLUTION` |
|---|---|---|
| Variant Record | Yes | Yes |
| Non-Variants Grouped | Yes - within a GQ range* | No - per-site |

\*non-variant sites grouped into contiguous positions within GQ-ranges, where the ranges are defined in the `##GVCFBlock`

**GVCFBlock** - block of genotype qualities (GQ) for which to group variants. We want to know what regions have lower or higher genotype qualities, hence the need for blocks

e.g. for three blocks - [5, 20, 60]
```
##GVCFBlock=minGQ=0(inclusive),maxGQ=5(exclusive)
##GVCFBlock=minGQ=5(inclusive),maxGQ=20(exclusive)
##GVCFBlock=minGQ=20(inclusive),maxGQ=60(exclusive)
```

[[REF](https://github.com/broadinstitute/gatk-docs/blob/master/gatk3-faqs/What_is_a_GVCF_and_how_is_it_different_from_a_%27regular%27_VCF%3F.md)]

**NOTES**
* Performing the route of, 1) HaplotypeCaller -> GVCF, 2) GenotypeGVCFs, does seem to increase the precision (fewer FPs) of variant-calling in practice

### gVCF vs. VCF

| | VCF | gVCF |
|---|---|---|
| Records for all sites whether or not there is a variant present | N | Y |
| Adheres to VCF specifications | Y | Y |
| Number of Samples | n | 1 (per-sample from HaplotypeCaller; CombineGVCFs output holds many) |

[[REF](https://www.internationalgenome.org/wiki/Analysis/Variant%20Call%20Format/vcf-variant-call-format-version-40)]
