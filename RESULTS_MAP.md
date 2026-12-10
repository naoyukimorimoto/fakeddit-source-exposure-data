# Data supporting the paper

Scores are fractions unless a field explicitly specifies percent or percentage points (pp). Case means weight cases equally. Case IDs identify source configurations, not individual Reddit posts. Hash fields identify original records or splits, not accessible post-level files.

| Paper item | Data |
|---|---|
| Table 1 / Figure 1 | [Experimental settings](DATA_AND_SETTINGS.md), [source grid](configs/source4_combinations.csv), [24 cases](configs/pretrained_roberta_cases.csv) |
| Table 2 / Table S1 / Figure 2 | [Seed summary](results/phase2b/full-c1c2-macos-arm64-20260920T153200Z/seed_summary.csv) and [36 evaluation chunks](results/phase2b/full-c1c2-macos-arm64-20260920T153200Z/). Use `new_macro_f1` and `new_accuracy` from the recorded runs, paired by method, extraction seed and case ID. Figure 2 shows independently sorted 100 × (seen − unseen) Macro-F1 gaps; equal ranks need not identify the same case. |
| Table 3 / Tables S4–S6 | [Same-24 pairs](results/paper/roberta-evidence-20260922/same24_pairs.csv), [summary](results/paper/roberta-evidence-20260922/same24_summary.csv), [class-wise and confusion results](results/paper/roberta-evidence-20260922/), [64 RoBERTa evaluations](results/pretrained_roberta/pretrained-roberta24-macstudio-mps-20260921-r1/final/per_evaluation.csv), [sentinel pairs](results/pretrained_roberta/pretrained-roberta24-macstudio-mps-20260921-r1/final/sentinel_pairs.csv) |
| Table 4 / Figure 3 | [Class-wise model gap data](results/analysis/same24_model_gap/), including `classwise_per_case.csv`, `classwise_summary.csv` and `case_model_gaps.csv` |
| Table 5 / Tables S7–S9 | [B/D case evaluations](results/analysis/pareidolia_bd_official/case_evaluations.csv), [case contrasts](results/analysis/pareidolia_bd_official/case_contrasts.csv) and [source contrasts](results/analysis/pareidolia_bd_official/source_contrasts.csv) |
| Table 6 / Tables S2–S3 | [Exact-title removal results](results/phase3a/phase3a-dedup-mac-20260927-r2/canonical_results.csv), [768 case-level evaluations](results/phase3a/phase3a-dedup-mac-20260927-r2/canonical_evaluations.csv), [intervention counts](results/phase3a/phase3a-dedup-mac-20260927-r2/intervention_summary.csv) |

The CSVs retain their stored values and column names, including source-record identifiers and checksums where present. Those identifiers document the stored results; they do not point to distributed prediction or model files.
