# Generative and classical ML

## 1. Film-like first-person shots from open-weight video models

**Question:** For a game built on first-person stunt shots, can an open-weight video model reach the look of commercial video generators, under three constraints: the output may ship in a product, no new paid account, and a fixed GPU budget on rented notebook GPUs?

### Model choice

Licences were read from the official model cards on the day of use (2026-12-08).

| Model | Licence | Decision | Reason |
|---|---|---|---|
| Wan 2.2 TI2V-5B | Apache-2.0; no claim on outputs | **Used** | Fits a 24 GB L4; 720p at 24 fps |
| Wan 2.2 A14B | Apache-2.0 | Not tried | Needs about 80 GB of GPU memory |
| LTX-Video | Open-weights licence; paid commercial licence above an annual revenue threshold | Not used | Licence condition; frequent identity drift in earlier tests |
| HunyuanVideo | Community licence excluding some regions | Not used | Cannot ship to all regions |

### Acceptance per round

Every clip was reviewed as a sheet of frames before use. A clip was rejected when hands, wheels or buildings broke, when the shot left the first-person view, or when success and failure could not be told apart.

| Round | Generated | Accepted | Main reasons for rejection | Change for the next round |
|---|---:|---:|---|---|
| 1 | 6 | 6 | — (two scenes) | — |
| 2 | 11 | 3 | View switched to a third person; the performer's own face appeared | Prompt keeps first person and "only my hands"; two seeds per shot |
| 3 | 16 | 3 | "Falling" was drawn as a second, empty motorbike; obstacle vanished at the decision frame | Failure redesigned as "blocked and engulfed" |
| 4 | 21 | 9 | Crossing walkway drawn along the travel direction; a night-to-dawn lighting jump | Night-only prompt fixed the lighting jump |
| 5 | 10 | 0 | Both new approach clips repeated the orientation failure (5 of 5 attempts over rounds 4–5; the 8 follow-up clips were not reviewed) | Generate the first frame with an image model, check its orientation, then animate it (image-to-video) |
| **Total** | **64** | **21 (33%)** | | |

- The decisive finding was a **systematic** failure, not noise: objects that should cross the view were always laid out along the direction of travel (5 of 5 attempts over rounds 4–5). Rewording the prompt did not change it, so the fix moved to a different control (image-to-video). Whether that fixes it is not yet measured.
- Cost: the A100 rendered a 73-frame clip in about 166 s against about 660 s on the L4 (≈4×), but A100 allocation was refused more often than not; rounds were planned to finish on an L4.

### Image model for game art

FLUX.2 klein 4B (Apache-2.0, not gated) was used for scene art, battle backgrounds, map cards and walking poses. Excluded: FLUX.1 schnell (gated), FLUX.1 dev and FLUX.2 klein 9B (non-commercial), SD 3.5 Large (revenue cap, gated). Of 53 images in the first batch, those whose ink line and colour did not match the existing character sheet were rejected; in a later portrait batch, 2 of 13 were accepted after the first attempt changed a character's hair colour and lost her signature cloak.

## 2. Model lifecycle with MLflow

**Question:** Can a full train → register → serve → monitor loop run on CPU only, both locally and on Databricks Free Edition?

| Task | Data | Model | Result | Time |
|---|---|---|---|---|
| Tabular classification | scikit-learn breast cancer, 455 train / 114 test | Logistic regression (champion) | accuracy 0.991, F1 0.993, ROC AUC 0.9997 | 0.8 s (all candidates) |
| | | Histogram gradient boosting | accuracy 0.974, F1 0.979, ROC AUC 0.9987 | |
| Image classification | Fashion-MNIST subset, 6,000 train / 1,000 test | Small neural network, 3 epochs, 2 CPU threads | accuracy 0.792, weighted F1 0.783 | 1.3 s |
| Drift monitoring | Same tabular features | Population Stability Index, alert at PSI ≥ 0.25 on ≥ 3 features | normal batch: 0 features drifted (max 0.13); shifted batch: 30 drifted, alert raised | — |

- The champion was chosen by ROC AUC and registered under an alias, so serving follows the alias instead of a version number.
- On Databricks Free Edition the same bundle validated, deployed and ran (training run 143 s, monitoring run 65 s), with schedules declared but paused.
- Limit: these are small public datasets chosen to exercise the pipeline, not to compete on accuracy.

## 3. Reasoning beyond correlation

A command-line checker writes propositions as SMT-LIB and asks Z3 for satisfiability, contradiction, entailment and counterexamples. Causal claims carry a label for the kind of evidence: correlation, prediction (Granger tests) or intervention (identification by adjustment sets). A claim with too few points or no documented causal graph is reported as undetermined rather than guessed.

## References

- Wan Team (2025). *Wan: Open and Advanced Large-Scale Video Generative Models.* [arXiv:2503.20314](https://arxiv.org/abs/2503.20314)
- Xiao, H., Rasul, K., & Vollgraf, R. (2017). *Fashion-MNIST: a Novel Image Dataset for Benchmarking Machine Learning Algorithms.* [arXiv:1708.07747](https://arxiv.org/abs/1708.07747)
- de Moura, L., & Bjørner, N. (2008). Z3: An Efficient SMT Solver. *TACAS 2008*, LNCS 4963, 337–340.
- Granger, C. W. J. (1969). Investigating Causal Relations by Econometric Models and Cross-spectral Methods. *Econometrica*, 37(3), 424–438.
- Pearl, J. (2009). *Causality: Models, Reasoning, and Inference* (2nd ed.). Cambridge University Press.
