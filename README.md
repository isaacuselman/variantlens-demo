# VariantLens demo

A static page that puts ClinVar, gnomAD v4.1, AlphaMissense, REVEL, CADD and Findlay 2018 BRCA1
saturation genome editing (SGE) scores on one row per BRCA1/BRCA2 variant. It opens on the BRCA1
variants where the SGE function class and ClinVar's settled call point opposite ways, and it holds
every ClinVar BRCA1/2 record (37,139 variants), searchable by variant key, ClinVar ID, protein
change or SGE cDNA change, with a permalink per variant.

**Research use only.** Not a clinical interpretation of any individual's variant. No patient data
is accepted, processed or stored. Everything here is public annotation data. Nothing on this page
is a validated predictor: on past ClinVar releases the triage order finds later upgrades to
pathogenic about as well as AlphaMissense alone.

## Data and terms

- **ClinVar** (NCBI), GRCh38 VCF, release 2026-12-21. Public data; cite ClinVar.
- **gnomAD v4.1** joint exomes and genomes, BRCA1/BRCA2 windows. Summary data released without
  restriction on use; cite gnomAD.
- **AlphaMissense** (Cheng et al., Science 2023, Google DeepMind). The downloaded file's header
  says CC BY-NC-SA 4.0, so the AlphaMissense values here are shared **non-commercially**, with
  attribution, under CC BY-NC-SA 4.0, and so is this table as a whole.
- **REVEL v1.3** (Ioannidis et al. 2016), via the gnomAD public mirror. Free for academic and
  non-profit use; commercial use needs a licence.
- **CADD v1.6** (Rentzsch et al. 2019), via the gnomAD public mirror. Free for non-commercial use.
- **Findlay et al., Nature 2018**, BRCA1 SGE function scores, MaveDB urn:mavedb:00000097-0-2 (CC0).

`table.json` is a snapshot built on 2026-12-26 (37,139 variants, 4.2 MB). The page code (`index.html`) is MIT licensed.
