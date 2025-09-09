# Introduction

There are three key applications of PCR primers:
  - **qPCR on cDNA** Short amplicon (80–150 bp) that **spans an exon–exon junction** so genomic DNA won’t amplify.
  - **Conventional RT-PCR or sequencing:** 150–400 bp, ideally within a single exon (for cDNA) or across **one intron** (for gDNA genotyping to distinguish cDNA vs gDNA).
  - **Genomic genotyping:** longer products that distinguish gDNA from cDNA.

The three applications look similar but the **differences come down to the template, the amplicon length, and the purpose**. Let me break them down clearly:

---

### **1. qPCR on cDNA (quantitative PCR)**

* **Template:** reverse-transcribed mRNA (cDNA).
* **Amplicon size:** short (80–150 bp).
* **Primer design rule:** at least one primer should **span an exon–exon junction**, so genomic DNA (gDNA) contamination won’t produce a false signal.
* **Purpose:** measure **gene expression levels** (how much DDX4 mRNA is present).
* **Why short products?** Shorter amplicons amplify more efficiently and reproducibly, which is essential for quantification.

---

### **2. Conventional RT-PCR or sequencing**

* **Template:** reverse-transcribed mRNA (cDNA), or occasionally gDNA if you’re validating exon/intron structure.
* **Amplicon size:** medium (150–400 bp).
* **Primer design rule:**

  * If on cDNA → often kept within a single exon (for cloning or sequencing).
  * If across gDNA → primers flank an intron so you can tell apart cDNA (short product) from genomic DNA (much longer product).
* **Purpose:** verify transcript presence/size, clone into vectors, or sequence to confirm identity.
* **Why longer products?** Enough length for sequencing reads or cloning, but still small enough to amplify reliably.

---

### **3. Genomic genotyping**

* **Template:** genomic DNA.
* **Amplicon size:** long (often several hundred bp to a few kb).
* **Primer design rule:** amplify across an intron or region of interest in genomic DNA.
* **Purpose:** check **genotype**, confirm gene structure, detect insertions/deletions, or distinguish alleles.
* **Why longer products?** Gives better resolution of structural differences (introns, indels, allelic variants).

---

### **Key takeaway:**

* **qPCR primers** → short, efficient, junction-spanning (expression quantification).
* **RT-PCR/sequencing primers** → medium-length, for transcript validation or sequencing.
* **Genotyping primers** → longer, for genomic DNA analysis.

---

## Comparison of Primer Design Applications

| Application                | Template              | Amplicon size     | Primer placement rule                          | Purpose                                   |
|-----------------------------|-----------------------|------------------|-----------------------------------------------|-------------------------------------------|
| **qPCR on cDNA**           | Reverse-transcribed mRNA (cDNA) | 80–150 bp        | At least one primer spans an **exon–exon junction** to avoid gDNA amplification | Quantify gene expression (how much mRNA is present) |
| **Conventional RT-PCR / sequencing** | cDNA (or gDNA for exon–intron validation) | 150–400 bp       | Within a single exon (cDNA) OR across an intron (to distinguish cDNA vs gDNA) | Verify transcript presence/size, clone into vectors, or sequence amplicons |
| **Genomic genotyping**     | Genomic DNA           | 300 bp – several kb | Across introns or genomic regions of interest | Determine genotype, confirm gene structure, detect indels/allelic variants |

