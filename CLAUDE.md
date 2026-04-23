# periodontal_ai

AI-Derived Transition Probabilities for Periodontal Disease Markov Models —
a cross-country (UK/US) validation study comparing ML survival models against
literature-derived parameters for periodontal disease economic modelling.

## Project structure

```
periodontal_ai/
├── data/
│   ├── literature_parameters/   # Workbook with literature-derived TPs (Edward)
│   ├── synthetic_population/    # SDV-generated datasets (AI scientist)
│   └── mimic_iv/                # RESTRICTED — PhysioNet DUA; never commit
├── models/
│   ├── dynforest/               # Primary: RSF with longitudinal covariates
│   ├── dynamic_deephit/         # Secondary: LSTM competing-risks model
│   └── msm_benchmark/           # Comparator: continuous-time multi-state Markov
├── outputs/
│   ├── transition_matrices/     # 72 JSON files (24 strata × 3 models)
│   └── performance_metrics/     # C-statistics, Brier scores, AUCs
├── economic_model/              # Python CCA Markov model (Edward)
├── manuscript/                  # Protocol docx and proposal md
└── docs/                        # MIMIC-IV prep guide and other docs
```

## Disease states

5-state model per 2018 EFP/AAP classification:
S1 Health → S2 Gingivitis/Stage I → S3 Stage II → S4 Stage III/IV → S5 Edentulism (absorbing)
Death is a competing absorbing state.

## Key constraints

- MIMIC-IV data must never leave local/institutional compute (PhysioNet DUA).
- All outputs are **transition intensities** (yr⁻¹), not discrete probabilities.
- Final deliverable: 24 stratified 5×5 Q matrices × 3 models = 72 files with
  bootstrap 95% CIs (1,000 iterations).

## Division of labour

- **Edward (health economist):** literature parameters, workbook, CCA Markov model, manuscript.
- **AI scientist:** synthetic population (SDV), DynForest, Dynamic-DeepHit, msm benchmark,
  transition matrix extraction, cross-country validation.

## Python environment

Requires Python ≥ 3.10. Key packages: `scikit-survival`, `pymsm`, `lifelines`, `sdv`,
`torch` (≥2.0), `numpy`, `scipy`.
