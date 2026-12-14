---
title: Gene Databases
slug: gene-databases
section: Databases
order: 10
summary: External gene-level annotation resources (GO, OMIM, ...) and how to query them.
tags: [go, omim, annotation]
updated: 2026-09-27
draft: false
---

# Gene Databases

## Gene Ontology (GO)
- **What:** Shared vocabulary to describe gene functions. It's organized into three aspects - Molecular Function (MF), Cellular Component (CC), and Biological Process (BP)
  - GO ontology is organized in DAG hierarchy like below, which shows a biological process for "hexose biosynthetic process"
  - Go Annotations provide relations between genes
- **Link:** https://geneontology.org
- **Access:** Free, CC BY 4.0
  - Ontology: `go-basic.obo` from https://current.geneontology.org/ontology/
    - Releases: [Current](https://current.geneontology.org/ontology/go-basic.obo) / [Archived](https://release.geneontology.org/)
  - Annotations: GAF files per species from https://current.geneontology.org/annotations/
- **Files:**
  - GAF (GO Annotation File), [download link](current.geneontology.org/annotations/goa_human.gaf.gz) - provides gene -> term and allows for co-annotations (e.g. these two genes share term 1, i.e. these two genes are related in the same process)
    ```
    $ grep "GO:0019319" goa_human.gaf | head -1
    UniProtKB	Q7LFX5	CHST15	involved_in	GO:0019319	PMID:11572857	IDA		P	Carbohydrate sulfotransferase 15	CHST15|BRAG|GALNAC4S6ST|KIAA0598	protein	taxon:9606	20061107	UniProt		UniProtKB:Q7LFX5
    ```

- **Example**: [hexose biosynthetic process, GO:0019319](https://www.ebi.ac.uk/QuickGO/term/GO:0019319)

![GO DAG for hexose biosynthetic process](https://geneontology.org/assets/hexose-biosynthetic-process.png)

*Source: [Gene Ontology documentation](https://geneontology.org/docs/ontology-documentation/)*

## Sequence Ontology (SO)

**Definition**: Terminology to describe the disposition of genetic sequence locations to be involved with biological processes, e.g. `binding_site`, `exon`
* Started by Gene Ontology Consortium
* [Browser](http://www.sequenceontology.org/browser/obob.cgi)
* Features
  * Annotation of nucleic acid sequence
  * DB representation

![Ensembl variant consequences](http://useast.ensembl.org/info/genome/variation/prediction/consequences.svg)

*Source: [Ensembl](https://useast.ensembl.org/info/genome/variation/prediction/predicted_data.html)*
