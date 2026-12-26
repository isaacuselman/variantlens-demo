# VariantLens demo

A static page that puts ClinVar, gnomAD v4.1, AlphaMissense, REVEL, CADD and Findlay 2018 BRCA1
saturation genome editing (SGE) scores on one row per BRCA1/BRCA2 variant. It opens on the 12 BRCA1
variants where the SGE function class and ClinVar's settled call point opposite ways, and it holds
every ClinVar BRCA1/2 record (37,139 variants), searchable by variant key, ClinVar ID, protein
change or cDNA change, with a permalink per variant.

**Research use only.** Not a clinical interpretation of any individual's variant. No patient data
is accepted, processed or stored. Everything here is public annotation data. Nothing on this page
is a validated predictor: against the BRCA1 SGE assay, AlphaMissense alone is the best free score,
and VariantLens's own evidence points add nothing to it. The point of the page is seeing the
sources side by side.

## Data and terms (checked 2026-12-26)

There is no single licence for `table.json`. Each source's values carry that source's terms:

- **ClinVar** (NCBI), GRCh38 VCF, release 2026-12-21. Available without restrictions; cite ClinVar.
- **gnomAD v4.1** joint exomes and genomes, BRCA1/BRCA2 windows. Open Database License (ODbL)
  v1.0: the gnomAD-derived values here (allele frequency, FAF95) are shared with attribution and
  stay open under the ODbL.
- **AlphaMissense** (Cheng et al., Science 2023, Google DeepMind). DeepMind's GitHub page licenses
  the predictions CC BY 4.0; the header of the 2023 file says CC BY-NC-SA 4.0, so they are treated
  here as non-commercial. Not validated for clinical use.
- **REVEL v1.3** (Ioannidis et al. 2016), via the gnomAD public mirror. Its authors: "freely
  available for non-commercial use".
- **CADD v1.6** (Rentzsch et al. 2019), via the gnomAD public mirror. Its authors: "freely
  available for all non-commercial applications"; commercial use needs a licence.
- **Findlay et al., Nature 2018**, BRCA1 SGE function scores, MaveDB urn:mavedb:00000097-0-2 (CC0).

Left off this page because no data licence for republishing their scores could be found:
BayesDel and popEVE. AlphaGenome outputs are not on the page either.

`table.json` is a snapshot built on 2026-12-26. The page code (`index.html`) is MIT licensed.
