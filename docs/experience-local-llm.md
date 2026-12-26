# Local LLMs and retrieval

**Question:** Retrieval over my own documents runs entirely on a CPU-only workstation. When a retrieval change looks better on the questions used to build it, does it still help on questions it has never seen?

## Setup

- Embeddings and indexes stay on the PC (bge-m3 family embeddings; see Chen et al., 2024). Local models are served with a request queue that limits how many are loaded at once.
- Questions and answers come from my own history: the title of an issue is the question, and the indexed files changed by the pull request that closed it are the answer. Files that most pull requests touch are removed from the answers, and repositories holding personal data are excluded. This gives labelled pairs without writing them by hand.
- Metrics: MRR (primary), hit@1, hit@5 and nDCG@10.

## Pre-registered test on unseen pairs

Two changes had looked promising on earlier splits: (H1) rewriting the question with a learned adapter, and (H2) a learned router that mixes repository-level and global results. Before building any new pairs, the hypotheses, the test, the correction and the decision rule were committed:

- test: two-sided sign-flip permutation at **repository** level (questions from one repository are not independent), 20,000 permutations; 95% bootstrap intervals (10,000 resamples); Holm correction over the two hypotheses; smallest effect of interest 0.02 MRR.
- adopt only if the repository-level interval excludes 0 **and** the Holm-adjusted p < 0.05 **and** the latency and storage cost are acceptable.

The new set had 57 pairs from 19 repositories, with no overlap with the 704 pairs used earlier.

| Hypothesis | Baseline MRR | Changed MRR | Δ MRR (repo-level 95% CI) | Holm p | Wins / ties / losses | Decision |
|---|---:|---:|---|---:|---|---|
| H1 question adapter (scoped) | 0.675 | 0.667 | −0.009 (−0.040 to +0.035) | 0.68 | 8 / 40 / 9 | Rejected |
| H2 learned router (global) | 0.430 | 0.465 | +0.036 (+0.005 to +0.058) | 0.047 | 11 / 45 / 1 | Statistically passed, **not adopted** |

- H2 passed the statistical bar narrowly but failed the cost bar: the production path had no stage for it and its added latency was not yet measured, so the default was not changed.
- Power was low: with the earlier effect sizes, 57 pairs gives 9–21% power; about 400 (H1) and 630 (H2) pairs would be needed. A null result here means "too small to see at this size", not "no effect".

## A rule that measured almost nothing

Adding a repository to the search when its name appears in the question seemed obvious. Measured: only 11 of 473 training titles (2.3%), 2 of 231 evaluation titles and 0 of 57 new titles contain a repository name, because issue titles rarely name their own repository. The rule is kept (it never fired wrongly in 13 matches) but its benefit cannot be shown with these questions, and it adds about 11 seconds per extra search on this CPU.

## A local LLM as a measuring instrument

For a story-driven game, the question was whether six characters have distinct voices. A local model (temperature 0, fixed prompt) was shown twelve anonymised lines and asked who speaks each one; the score is the number of correct guesses. LLM judges are known to carry biases (Zheng et al., 2023), so the instrument was frozen before the rewrite and only the lines were changed.

| Seed (which 12 lines) | 20261208 | 11 | 7 | 3 | 42 | 5 | 9 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Before rewrite | 12 | 8 | 6 | 7 | — | — | — |
| After rewrite | 10 | 12 | 12 | 10 | 10 | 12 | 10 |

- The first score (12/12 on one seed) looked like success; other seeds showed 6–8, so the single-seed result was over-fitted to one draw of lines.
- After rewriting 23 lines against a written voice guide, every seed scored at least 10 (mean 10.86). Seeds 5 and 9 were not run until the end, as a guard against tuning to the seeds already seen.
- Limit: this shows the lines are distinguishable to one model, not that human readers find the voices distinct.

## References

- Chen, J. et al. (2024). *BGE M3-Embedding: Multi-Lingual, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation.* [arXiv:2402.03216](https://arxiv.org/abs/2402.03216)
- Zheng, L. et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* NeurIPS 2023 Datasets and Benchmarks. [arXiv:2306.05685](https://arxiv.org/abs/2306.05685)
- Holm, S. (1979). A simple sequentially rejective multiple test procedure. *Scandinavian Journal of Statistics*, 6(2), 65–70.
- Efron, B. (1979). Bootstrap methods: another look at the jackknife. *The Annals of Statistics*, 7(1), 1–26.
