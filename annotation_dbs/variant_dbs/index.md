# Variant Databases

## ClinVar

**Significance**
* Contains genetic variants, which are then interpreted for their clinical significance by submitters (clinical labs, researchers, expert panels)

## HGMD

Human Gene Mutation Database

## Genome Aggregation Database (gnomAD)

**What is it?** Coalition of investigators aggregating genomic sequencing data and making summary data available to the wider community
* Previously the Exome Aggregation Consortium (ExAC)

**Significance**
* Diversity - represented samples
* Size - [~76,000 WGS in v3.1](https://gnomad.broadinstitute.org/news/2020-10-gnomad-v3-1-new-content-methods-annotations-and-data-availability/); v4 adds ~730,000 exomes (~76,000 genomes)
* Summary statistics
  * Population allele frequency - useful for checking for rare variants b/c it allows for fairly accurate population frequency measurements

## gnomAD-SV

* Sequence-resolved reference for SVs
* 14,891 genomes, 32X coverage
* Diversity
  * 46.1% European
  * 34.9% African/African American
  * 9.2% East Asian
  * 8.7% Latino samples

## 1000 Genomes Project

* n = 2,504; ~7X coverage (Phase 3, low-coverage)
  * Later re-sequenced at 30X by NYGC (3,202 samples, including the 2,504)

## Validation Samples (HG/NA)

NOTE - the NA & HG IDs are two names for the SAME individual (e.g. NA12878 = HG001); NA12878 and NA24385 are DIFFERENT individuals, but both represent gold standards

* GIAB (HG001-HG007): Genome in a Bottle Consortium (NIST) benchmark IDs
* NIGMS (NA): Coriell Institute Human Genetic Cell Repository
* NOTE - 1000 Genomes also uses an HG prefix for Coriell samples (e.g. HG00096), which is unrelated to the GIAB numbering


| NA ID   | HG ID | Sex    | Ethnicity        | Relationship / Notes |
|:--------|:------|:-------|:-----------------|:---------------------|
| NA12878 | HG001 | Female | European         | Gold-standard sample |
| NA24385 | HG002 | Male   | Ashkenazi Jewish | Son; structural variants |
| NA24149 | HG003 | Male   | Ashkenazi Jewish | Father |
| NA24143 | HG004 | Female | Ashkenazi Jewish | Mother |
| NA24631 | HG005 | Male   | Han Chinese      | Son |
| NA24694 | HG006 | Male   | Han Chinese      | Father |
| NA24695 | HG007 | Female | Han Chinese      | Mother |