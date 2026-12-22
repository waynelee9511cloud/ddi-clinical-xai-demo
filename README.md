# Clinical DDI Decision-Support XAI Cards — Interactive Demo

Interactive clinician-facing prototype for the **Seven-Layer Clinical AI Verification and Governance Layer** for Drug–Drug Interaction (DDI) alert prioritization.

- **Author:** Wayne Lee
- **Affiliation:** Master's Program in Artificial Intelligence in Medicine, College of Medicine, Taipei Medical University
- **Live Interactive Demo:** https://waynelee9511cloud.github.io/ddi-clinical-xai-demo/

## Key Prototype Features

- **Triage-First Clinical Queue:** Defaults directly to **Tier 1 · Priority Review (36 alerts)**, with one-click switching to **Tier 2 · Additional Review / Fail-Safe (52 alerts)**, **Tier 3 · Standard Retained (12 alerts)**, **All 100 Benchmark Alerts**, and **6 Highlighted Scenarios**.
- **Zero Alert Suppression:** 100% of original knowledge-base alerts remain visible across all triage tiers.
- **Five-Layer Separated Clinical Explainability:** Strictly separates patient laboratory context, NIH PubChem physicochemical profiles, upstream molecular AI predictions (led by T-DDI), multi-database evidence (US FDA DailyMed, Merative Micromedex, DDInter 2.0, Taiwan FDA), and clinical action guidance.

## Privacy & Data Notice

All 100 interactive alert cards displayed in this web prototype represent **100% synthetic controlled clinical vignettes** constructed from public US FDA / NLM DailyMed drug labels and NIH PubChem data. **Zero real patient data, zero Protected Health Information (PHI), and zero individual EHR records** are included in this repository. External validation metrics shown in the top summary bar are strictly aggregate statistics.
