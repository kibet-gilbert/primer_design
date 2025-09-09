# Goal

**Objective:** How to design primers targetting DDx4 gene in Gallus gallus (chicken).

DDX4 (aka **VASA**, sometimes “CVH” for *chicken vasa homolog*) is the classic germ-cell marker in birds and other animals. Here’s a clean, reproducible way to design solid primers for **Gallus gallus**.

---

# 1) Decide the Application - Determines the choice of *what* you’re amplifying

* **qPCR on cDNA (recommended):** Short amplicon (80–150 bp) that **spans an exon–exon junction** so genomic DNA won’t amplify.
* **Conventional RT-PCR or sequencing:** 150–400 bp, ideally within a single exon (for cDNA) or across **one intron** (for gDNA genotyping to distinguish cDNA vs gDNA).
* **Genomic genotyping:** longer products that distinguish gDNA from cDNA.
  - Read more on this here: [Differences between applications of Primers](./primer_design_application.md)

(DDX4/VASA background for context. ([ScienceDirect][1], [PMC][2]))

---

# 2) Obtain the reference sequence - transcript/exon structure

Use either source (both work well):

* **NCBI Gene → RefSeq mRNA** (copy FASTA of the principal chicken DDX4 transcript).  
  - [NCBI Gene → RefSeq mRNA](https://www.ncbi.nlm.nih.gov/gene/?term=ddx4+Gallus+gallus)  
* **Ensembl (Gallus gallus) → DDX4** (download the cDNA sequence + GTF to see exon coordinates).  
  - [Ensembl → Gallus gallus → DDX4](https://www.ensembl.org/Gallus_gallus)  
![NCBI Gene Database Genomic Regions Transcripts And Products image](../data/genomicRegionsTranscriptsAndProducts.png "NCBI Gene Database Genomic Regions Transcripts And Products")

Download the cDNA FASTA sequence of the principal transcript. You’ll use these sequences in the next step with Primer-BLAST / Primer3. For the actual primer-design engines and settings, see below. ([primer3plus.com][3])  

---

# 3) Primer Design Methods (two easy routes)

### A) NCBI Primer-BLAST (point-and-click, with genome-wide off-target check)

1. Open [**Primer-BLAST**](https://www.ncbi.nlm.nih.gov/tools/primer-blast/).
2. **Template:** paste the DDX4 **cDNA** sequence (RefSeq/Ensembl).
3. **Organism:** *Gallus gallus (taxid:9031)*.
4. **Target specificity:**
   - Keep default database;
   - Turn on “**consider exon/intron structure**”;
   - Check the option to **span an exon–exon junction** (enter the junction or let Primer-BLAST search if you provide exon positions).
5. **PCR product size:**
   - qPCR: **80–150 bp**
   - Regular RT-PCR: **150–300 bp**
6. **Primer params (good, conservative defaults):**
   - Primer size: **20 bp (min 18, max 24)**
   - Tm: **60 °C (min 58, max 62)**
   - GC% content: **40–60%**
   - Max homopolymer run: **≤4**
   - Max 3′ complementarity (dimer): **≤3**
7. Click **Get Primers:**
   - Choose pairs with 0 off-targets and;
   - An amplicon that crosses a junction.  
   Why Primer-BLAST/these settings: it chains Primer3 with whole-genome off-target screening. ([primer3plus.com][3])

### B) Primer3 (for full control)

1. Input the **DDX4 cDNA** sequence into [Primer3Plus](https://primer3plus.com).  
2. If you are targetting an exon junction-spanning amplicon, set **TARGET** around the exon junction (or use **MISPRIMING\_LIBRARY** and **PRIMER\_EXPLAIN\_FLAG=1** to inspect candidates).
3. Use the same size/Tm/GC constraints as above.  
   Primer3 parameter rationale and manual.

---

# 4) Validation (strongly recommended)

* **In-silico PCR** - [UCSC Genome Browser → Tools → In-Silico PCR](https://genome.ucsc.edu/cgi-bin/hgPcr). Rapidly align PCR primer pairs to the genome.  
* **BLAST** the amplicon sequence against *Gallus gallus* genome. Also sequence the expected product region and run a quick BLAST vs *Gallus gallus*.  
* **Avoid common SNPs** in primer binding sites if any poultry db you use lists them. Simply choose regions with clean alignments in multi-species MSA.
* **mRNA-only amplification:** 
   - Keep at least **one primer spanning a junction** or
   - Place primers in **different exons** with a large intron between them so gDNA would be too large to amplify efficiently.
* **Secondary structure check:** 
   - Check primer dimerization with Primer3 or IDT OligoAnalyzer.
   - Quick mFold/UNAFold look if you run into poor amplification.

---

# 5) Wet-lab setup (qPCR example)

* **Amplicon:** 90–130 bp,
* **Tm:** ≈ 60 °C, anneal/extend 60 °C.
* **Primer Concentration:** 300–500 nM.
* **Controls:**
   - No-RT control (tests genomic DNA carryover),
   - No-template control,
   - Melt-curve (single peak expected).
* **Efficiency Tests:** 5-point 10-fold dilution → 90–110% efficiency.

---

# 6) If you prefer published, validated primers (quick start)

Literature often refers to DDX4 as **CVH** in chicken. Many groups use DDX4/VASA in chicken; if you’d like literature-validated pairs (for RT-PCR/qPCR), you can lift primer sequences from studies targeting **Cvh/DDX4** in *Gallus gallus* and re-check them in Primer-BLAST to ensure they’re specific to your genome build and transcript. (Background on chicken DDX4/CVH usage in the literature. ([PMC][2]))

---

## Example Copy-Paste Primer-BLAST settings (qPCR cDNA)

* **PCR product size:** 80–150
* **Primer melting temperature (°C):** Min 58, Opt 60, Max 62
* **Primer size (nt):** Min 18, Opt 20, Max 24
* **Max GC%:** 60; **Min GC%:** 40
* **Max Poly-X:** ≤4
* **Database for specificity checking:** RefSeq representative genomes (or *Gallus gallus* genome)
* **Organism:** *Gallus gallus*
* **Exon junction span:** required for one primer (or place primers in different exons)
* **Exclude predicted transcripts** if you only want well-supported isoforms (optional)

---
## Next Steps

Once primers are designed:
1. Order from a vendor (IDT, Eurofins, etc.).  
2. Validate experimentally with qPCR/RT-PCR.  
3. Archive successful primer sets in `examples/`.

---

[1]: https://www.sciencedirect.com/science/article/abs/pii/S1874939913000680?utm_source=chatgpt.com "The DEAD-box helicase Vasa: Evidence for a multiplicity of functions ..."
[2]: https://pmc.ncbi.nlm.nih.gov/articles/PMC6602510/?utm_source=chatgpt.com "MRPrimerW2: an enhanced tool for rapid design of valid high-quality ..."
[3]: https://www.primer3plus.com/primer3plusHelp.html?utm_source=chatgpt.com "Help - Primer3Plus"

