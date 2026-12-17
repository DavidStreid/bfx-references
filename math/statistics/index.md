# Interesting Statistics

## Variants

### HET/ALT Ratio

* Approximately 4-5 million variants (vs. reference) per genome typically ([1000 Genomes](https://www.nature.com/articles/nature15393))
* The HET/HOM-ALT ratio is ~1.5-2.0 (varies by ancestry; higher in African populations)
* The proportion of NON-HET of child for either Mom or Dad's sites of HET is ~0.5
  * Why - at a parent's HET site the child inherits either allele w/ 50% probability, so ~half of those sites are HET in the child and ~half are REF or HOM (depending on the other parent). See [MCC](../../ngs/variant_calling/#mcc---maternal-contamination)
  * NON-HET = (REF + HOM) / (REF + HET + HOM)


### GWAS

Most disease-associated variants in GWAS are in noncoding regions (Reference: [Beyond GWASs: Illuminating the Dark Road from Association to Function](https://pmc.ncbi.nlm.nih.gov/articles/PMC3824120/))


## Coverage

### Coverage Signal

* Uniform coverage is very important for determining CNVs - i.e. noise could be considered a variant

### Calculating Read Depth and Read Count

This may seem simple, but to illustrate reads required to achieve certain depth - 

* Coverage counts sequenced bases
* Number of reads depends on read length, not insert size

E.g. For 2 x 150 bp paired-end reads, how many reads for...

**30X coverage, 1000bp region size -> 100 read pairs
```
30X * 1000 (bp / X) ~ 30,000 bases
30,000 bases * (1 read / 150 bases) = 200 reads = 100 read pairs
```

**15X coverage, 1000 bp region** -> 50 read pairs
```
15X * 1000 (bp / X) ~ 15,000 bases
15,000 bases * (1 read / 150 bases) = 100 reads = 50 read pairs
```

## Concordance

* **Definition** - Probability a pair of individuals will have a trait given that one of the pair has a trait
  * Think, whether or not twins share the same trait
