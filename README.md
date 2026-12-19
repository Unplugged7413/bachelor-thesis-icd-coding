# Automated mapping of clinical reports to ICD-10/11

Bachelor thesis (BKP 85487), TUKE FEI — supervisor: Ing. Sylvia Maťašová.
Goal: automatically assign ICD-10/11 diagnosis codes to unstructured
clinical text. Focus of the thesis: rare diagnoses (few-shot / zero-shot).

## Plan
- Literature review + dataset exploration (CodiEsp) — December
- Baseline (TF-IDF + logistic regression) + evaluation protocol — January
- BERT baseline + rare code focus — February
- Paper based on conference_template — March/April

## Repository content
- `codiesp_exploration.ipynb` — exploratory analysis of the CodiEsp-D dataset
  (Zenodo 3837305): code frequency distribution (long tail), few-shot and
  zero-shot statistics, document lengths.

- `codiesp_tfidf_baseline.ipynb` — TF-IDF + logistic regression baseline with the
  fixed evaluation protocol (strict exact-match micro/macro F1, per-frequency-group
  macro F1, R@k).
