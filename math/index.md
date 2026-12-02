

## Hardy–Weinberg Principle

**Allele frequencies**

- *p* — frequency of the WT (REF) allele
- *q* — frequency of the ALT allele

$$p + q = 1$$

$$(p + q)^2 = p^2 + 2pq + q^2 = 1$$

**Genotype frequencies**

| Term | Genotype |
|------|----------|
| $p^2$ | HOM WT |
| $2pq$ | HET |
| $q^2$ | HOM ALT |

### Applications

#### Disease Prevalence ($P$)

**Recessive mode of inheritance**

Only homozygous variants express the disease:

$$P = q^2 \quad\Longrightarrow\quad q = \sqrt{P}$$

**Dominant mode of inheritance**

$$P = 2pq + q^2$$

If the disease is sufficiently rare, $q$ is tiny, so $p \approx 1$ and $q^2$ is negligible. Then $P$ can be approximated as:

$$P \approx 2q$$

$$q \approx \frac{P}{2}$$



**Example**
Take, for instance, identifying the allele frequencies for a disorder with a prevalence of $P = 1 / 1{,}000{,}000{,}000 = 10^{-9}$.

**Recessive**

$$q = \sqrt{P} = \sqrt{10^{-9}} \approx 0.0000316227766 \approx 3.16 \times 10^{-5}$$

**Dominant**

$$q \approx \frac{P}{2} = \frac{10^{-9}}{2} = 0.0000000005 = 5 \times 10^{-10}$$


## B-Allele Frequency (BAF)

**Allelic signal / read counts**

- *A* — read count for REF ("A") allele in sample
- *B* — read count for ALT ("B") allele in sample

$$\text{BAF} = \frac{B}{A + B}$$

**Expected diploid (2n) behavior**

| State | Genotype | Typical BAF |
|------|----------|-------------|
| Homozygous reference | `AA` | $\approx 0.0$ |
| Heterozygous | `AB` | $\approx 0.5$ |
| Homozygous alternate | `BB` | $\approx 1.0$ |

## Applications

### Copy Number Variation (CNV) & Aneuploidy

**Segmental or whole-chromosome gain**

Extra copies shift allele ratios away from $0.5$ for heterozygous sites:

$$\text{BAF}_{\text{AAB}} \approx \frac{1}{3} \approx 0.33, \qquad \text{BAF}_{\text{ABB}} \approx \frac{2}{3} \approx 0.67$$

**Hemizygous deletion (loss of one copy)**

Heterozygous calls are lost in a pure deletion, leaving only homozygous states:

$$\text{BAF}_{\text{A}} \approx 0.0, \qquad \text{BAF}_{\text{B}} \approx 1.0$$

### Loss of Heterozygosity (LOH) & Mirrored BAF (mBAF)

**Copy-neutral LOH**

Total copy number stays at $2n$, but both copies come from one parent (`AA` or `BB`), collapsing the $0.5$ heterozygous band toward $0.0$ and $1.0$.

**Mirrored BAF**

To summarize allelic imbalance across a region without losing sign symmetry around $0.5$:

$$\text{mBAF} = \max(\text{BAF},\, 1 - \text{BAF})$$

### Tumor Purity / Mosaicism Estimation

For a pure clonal heterozygous shift with allelic fraction $f_{\text{alt}}$ in the altered fraction and tumor purity (or mosaic cell fraction) $\alpha$:

$$\text{BAF}_{\text{observed}} \approx (1 - \alpha)(0.5) + \alpha f_{\text{alt}}$$

**Example**
Take, for instance, a heterozygous site (`AB`) in a sample with mosaicism or tumor purity $\alpha = 0.40$ where the altered cell fraction has `ABB` ($\text{BAF}_{\text{alt}} = 2/3 \approx 0.667$), while normal cells have $\text{BAF}_{\text{normal}} = 0.50$:

$$\text{BAF}_{\text{observed}} \approx (1 - 0.40)(0.50) + 0.40 \times \frac{2}{3} = 0.30 + 0.2667 \approx 0.567$$


## B-Allele Frequency (BAF)

**Allelic signal / read counts**

- *A* — signal intensity or read count supporting the REF ("A") allele in a sample
- *B* — signal intensity or read count supporting the ALT ("B") allele in a sample

$$\text{BAF} = \frac{B}{A + B}$$

**Expected diploid (2n) behavior**

| State | Genotype | Typical BAF |
|------|----------|-------------|
| Homozygous reference | `AA` | $\approx 0.0$ |
| Heterozygous | `AB` | $\approx 0.5$ |
| Homozygous alternate | `BB` | $\approx 1.0$ |

### Applications

#### Copy Number Variation (CNV) & Aneuploidy

**Segmental or whole-chromosome gain**

Extra copies shift allele ratios away from $0.5$ for heterozygous sites:

$$\text{BAF}_{\text{AAB}} \approx \frac{1}{3} \approx 0.33, \qquad \text{BAF}_{\text{ABB}} \approx \frac{2}{3} \approx 0.67$$

**Hemizygous deletion (loss of one copy)**

Heterozygous calls are lost in a pure deletion, leaving only homozygous states:

$$\text{BAF}_{\text{A}} \approx 0.0, \qquad \text{BAF}_{\text{B}} \approx 1.0$$

#### Loss of Heterozygosity (LOH) & Mirrored BAF (mBAF)

**Copy-neutral LOH**

Total copy number stays at $2n$, but both copies come from one parent (`AA` or `BB`), collapsing the $0.5$ heterozygous band toward $0.0$ and $1.0$.

**Mirrored BAF**

To summarize allelic imbalance across a region without losing sign symmetry around $0.5$:

$$\text{mBAF} = \max(\text{BAF},\, 1 - \text{BAF})$$

#### Tumor Purity / Mosaicism Estimation

For a pure clonal heterozygous shift with allelic fraction $f_{\text{alt}}$ in the altered fraction and tumor purity (or mosaic cell fraction) $\alpha$:

$$\text{BAF}_{\text{observed}} \approx (1 - \alpha)(0.5) + \alpha f_{\text{alt}}$$

**Example**
Take, for instance, a heterozygous site (`AB`) in a sample with mosaicism or tumor purity $\alpha = 0.40$ where the altered cell fraction has `ABB` ($\text{BAF}_{\text{alt}} = 2/3 \approx 0.667$), while normal cells have $\text{BAF}_{\text{normal}} = 0.50$:

$$\text{BAF}_{\text{observed}} \approx (1 - 0.40)(0.50) + 0.40 \times \frac{2}{3} = 0.30 + 0.2667 \approx 0.567$$
