# Protein Databases

## Pfam

REF: [EBI/EMBL Training](https://www.ebi.ac.uk/training/online/courses/pfam-creating-protein-families/)

**Description** - DB of conserved evolutionary units
* NOTE - Pfam is now hosted within [InterPro](https://www.ebi.ac.uk/interpro/) (the standalone Pfam site was retired in 2023)
* Components:
  * Multiple sequence alignment
  * Profile hidden Markov model (HMM)

**Method** - Profile Hidden Markov Models (HMMs)
* pHMM is then used in an hmmsearch against reference proteomes that pass the inclusion threshold, i.e. that reference has that pHMM's feature

<!-- TODO image (PDF p.39): MSA -> profile HMM diagram, from EBI training course above -->

**Categories** - based on length & nature

<!-- TODO image (PDF p.39): Pfam entry types diagram, from EBI training course above -->

* **Family** - shared common evolutionary origin
* **Domain** - Distinct functional/structural units
* **Repeats** - short, repeated sequences within a protein
* **Motifs** - e.g. metal-binding
* **Coiled-Coil** - heptad repeat
* **Disordered** - intrinsically disordered regions
