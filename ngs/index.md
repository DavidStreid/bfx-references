# Next-Generation Sequencing (NGS)

## Platform Outline

* **Primary** - Demultiplexing: Converting sequencer output to nucleotide sequences (unaligned)

  * E.g. Demultiplexing BCL to FASTQ

  * **Input files:**
    * `BCL` / `CBCL` — Illumina image files
    * POD5 (`.pod5`) / FAST5 (`.fast5`) - Oxford Nanopore Input
  * **Output files:**
    * `FASTQ` — Nucleotide sequences
    * `UBAM` - unaligned BAM files (for methylation data)

* **Secondary** - Alignment and variant calling

  * E.g. FASTQ -> BAM/VCF

  * **Input files:**
    * `FASTQ` — Sequencing reads
    * `FASTA` — Reference genome

  * **Output files:**
    * `SAM` / `BAM` / `CRAM` - Alignment files
    * `VCF` — Variant calls with quality metrics, filter information, and depth information
    * `GVCF` — Per-sample variant calls, including reference-confidence information

  * **Variant and genotype fields:** VCFs can receive further annotations, but these fields are populated in secondary analysis
    * `QUAL` — Variant-level confidence score
    * `FILTER` — Variant-level filtering status
    * `INFO` — Site-level annotations (e.g., DP, AF, MQ)
    * `FORMAT` — Sample-level annotations (e.g., GT, GQ, AD, DP, PL)

* **Tertiary** - Interpretation of variant calls with additional context from external datasources

  * E.g. Adding the GNOMAD frequency to variant calls in the VCF

  * **Input files:**
    * `VCF / BCF` — Variant calls
    * `GTF / GFF3` — Gene and transcript annotations
    * `PED` — Sample pedigree and family relationships

  * **Output files:**
    * `VCF` — Annotated variant calls
    * `TSV / CSV` — Annotated and filtered variant tables
