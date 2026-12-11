# SAM/BAM

## Read Orientations

Paired-end reads allow for enhacned detection of variants, specifically structural.

IGV will visualize the orientation, but whether the orientation is normal or unusual can be determined from the SAM

```
NORMAL:  F1R2, F2R1
UNUSUAL: F1F2, R1R2
```

### SAM Example

The important fields from a SAM to determine orientation are,

* `QNAME` - Run info of read pair, usually something like `<instrument>:<run>:<flowcell>:<lane>:<tile>:<cluster_coordinates>`
* `FLAG` - See flags below
* `RNAME` (3), `RNEXT` (7) - read location & mate location, `=` indicates mate is on the same chromosome
* `POS` (4), `PNEXT` (8) - read position & mate position
* `TLEN` (9) - Positive for read and negative for mate

```
@HD	VN:1.6	SO:coordinate
@SQ	SN:chr1	LN:248956422
@RG	ID:rg1	SM:sample1	PL:ILLUMINA
pairA	99	chr1	100	...	...	=	300	220	...	...	...
pairA	147	chr1	300	...	...	=	100	-220	...	...	...
pairB	163	chr1	500	...	...	=	680	200	...	...	...
pairB	83	chr1	680	...	...	=	500	-200	...	...	...
pairC	65	chr1	1000	...	...	=	1250	270	...	...	...
pairC	129	chr1	1250	...	...	=	1000	-270	...	...	...
pairD	113	chr1	2000	...	...	=	2190	210	...	...	...
pairD	177	chr1	2190	...	...	=	2000	-210	...	...	...
```

| Pair | FLAGs     | Orientation | Status  |
|------|-----------|-------------|---------|
| A    | 99 / 147  | F1R2        | NORMAL  |
| B    | 163 / 83  | F2R1        | NORMAL  |
| C    | 65 / 129  | F1F2        | UNUSUAL |
| D    | 113 / 177 | R1R2        | UNUSUAL |

To read the flags, see [Explain SAM Flags](https://broadinstitute.github.io/picard/explain-flags.html). Below are only the relevant flags for the example reads.

| Bit  | Value | Meaning                                                   |
|------|-------|-----------------------------------------------------------|
| 0x1  | 1     | read is paired                                            |
| 0x2  | 2     | proper pair (the aligner's judgement)                     |
| 0x10 | 16    | this read is on the reverse strand (R); if unset, forward (F) |
| 0x20 | 32    | its mate is on the reverse strand                         |
| 0x40 | 64    | this is read 1                                            |
| 0x80 | 128   | this is read 2                                            |



## Unmapped BAM (uBAM)

* Method of preserving metadata for raw sequencing data ([REF](https://blastedbio.blogspot.com/2011/10/fastq-must-die-long-live-sambam.html)), specifically methylation
* Creation
  * BCL -> SAM: [IlluminaBasecallsToSam](https://gatk.broadinstitute.org/hc/en-us/articles/360037268731-IlluminaBasecallsToSam-Picard-)
  * FASTQ -> SAM: `FastqToSam` (Picard) - no alignment needed
* Advantages
  * Works on paired vs. single-end reads
