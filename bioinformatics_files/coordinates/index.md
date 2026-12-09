# Coordinates

Describes bioinformatics files that describe genomic locations

## Zero-vs-One-Based

| Type | 0-based | 1-based |
|---|---|---|
| | PSL | |
| Coordinates | BED | Interval Lists |
| Alignment | BAM | SAM |
| Variant | BCFv2 | VCF |
| | | GFF |
| | | Wiggle |

### Example

```
base:     G  A  T  T  A  C  A  G  G  C
1-based:  1  2  3  4  5  6  7  8  9  10      <- positions name the BASES
0-based: 0  1  2  3  4  5  6  7  8  9  10    <- positions name the GAPS between bases
```

| Variant | Change | 1-based closed (VCF) | 1-based (HGVS / samtools region) | 0-based (BED) |
|---|---|---|---|---|
| SNV | `C` at base 6 → `T` | `POS=6 REF=C ALT=T` | `g.6C>T` / `chr1:6-6` | `chr1  5  6` |
| Deletion | remove `TT` (bases 3-4) | `POS=2 REF=ATT ALT=A` | `g.3_4del` / `chr1:3-4` | `chr1  2  4` |
| Insertion | add `GT` between bases 5 & 6 | `POS=5 REF=A ALT=AGT` | `g.5_6insGT` | `chr1  5  5` |

## Interval Lists

**Description** - subsets of genomic regions

* e.g. `.list`, `.intervals`, `.interval_list`

**Formats** -

Picard-style: `.interval_list`
```
@HD     VN:1.0  SO:coordinate
@SQ     SN:1    LN:249250621    AS:GRCh37
@SQ     SN:2    LN:243199373    AS:GRCh37
1       30366   30503   +       target_1
...
```
* NOTE - Sequence dictionary required

GATK-style: `.list`
```
# No sequence dictionary required, 1-based
<chr>:<start>-<stop>
chr1:30366-30503
```

BED File: `.bed`
* 0-based for start coordinates

VCF File: `.vcf`
