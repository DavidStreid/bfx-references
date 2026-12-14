# Phenotype & Disorder Databases

Core Gene-Disorder Databases. See [OMIM](../#omim) for the gene-centric database

## Databases

### HPO - Standardization & Phenotype

**Human Phenotype Ontology**

**Phenotype-Centric** - ontology for phenotypes so includes disease-phenotype annotations as well
* e.g. Marfan Syndrome ([ORPHA](https://hpo.jax.org/browse/disease/ORPHA:558), [OMIM](https://hpo.jax.org/browse/disease/OMIM:154700)) is the disorder with many HPO terms such as "joint hypermobility" (HP:0001382)

**Data Format** - Directed acyclic graph

**Advantages**
* Computational logic possible - connects related symptoms
* Comprehensive Data Associations - both Orphanet & OMIM
  * NOTE - cannot link Orphanet & OMIM (use Orphanet's OMIM cross-references or Mondo for that)

### Orphanet - Public Health & Disorder/Phenotype

**Disorder/Phenotype Centric** - Focus on health policy & epidemiology

**IDs**: ORPHA

**Curations**: Links between OMIM

**Advantages**
* Prevalence Data for Epidemiology
* Orphan Drugs - medicines approved for rare diseases


### OMIM vs. Orphanet

Important though - Orphanet will curate the links to OMIM

| Feature | OMIM | Orphanet |
|---|---|---|
| Primary Identifier | MIM Number (6 digits) | ORPHAcode |
| Core Philosophy | Gene-centric (Genotype-Phenotype) | Disease-centric (Clinical Entity) |
| Scientific Scope | All Mendelian/genetic disorders | All Rare Diseases (Genetic + Non-Genetic) |
| Data Hierarchy | Mostly flat (grouped by Phenotypic Series) | Highly hierarchical (Medical classifications) |
| Non-Genetic Content | Limited (mostly susceptibility/complex traits) | Extensive (Autoimmune, infectious, toxic, etc.) |
| Mapping Logic | Focuses on gene-disease causality | Links to ICD, SNOMED, and OMIM |
| Curation Method | Expert literature review (Johns Hopkins) | Expert review + Global consortium validation |
| Clinical Resources | Molecular synopses & allelic variants | Orphan drugs, prevalence, & expert centers |
| Ontology Tool | Not an ontology (flat structure) | ORDO (Orphanet Rare Disease Ontology) |
| Primary Goal | Catalog human genes and genetic disorders | Standardize coding for healthcare & research |

## Phenotype vs. Disorder

* Often fuzzy with OMIM & Orphanet. There is not direct overlap
  * OMIM - Uses phenotypes, which can include disease, syndrome, or clinical presentation
  * Orphanet - Uses more narrowly defined disorders, but not exactly


* Study identifying mapping of Orphanet terms to other databases, specifically OMIM found out of 6,527 Orphanet terms, only 4,141 were mapped to OMIM (REF: [The Orphanet Nomenclature](https://pmc.ncbi.nlm.nih.gov/articles/PMC13392525/?utm_source=chatgpt.com))

| Relationship | Number |
|---|---:|
| Orphanet disorders with at least one phenotypic OMIM mapping | 4,141 |
| Of those, with an exact OMIM match | 3,319 |
| With a non-exact or narrower/broader relationship | 822 |

### HPO-defined Disease

* Criteria - has all,
  * Etiology (causation) that is known or unknown
  * Time Course
  * Set of Phenotypic Features
  * Characteristic response to treatments
* **Example**
  * Disease - Cold
    * Cause: Virus
    * Phenotypic Features: Fever, cough, runny nose, fatigue
    * Time Course: relatively acute onset
    * Treatment - bed rest, aspirin, nasal sprays
* **Challenges**
  * Diseases that are phenotypes of other diseases
