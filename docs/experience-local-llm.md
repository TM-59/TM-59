# Local LLMs and retrieval / ローカルLLMと検索

**Question / 問い:** Retrieval over my own documents runs entirely on a CPU-only workstation. When a retrieval change looks better on the questions used to build it, does it still help on questions it has never seen?
自分の文書の検索は GPU なしの端末の中だけで動く。作る時に使った問いで良く見えた改良は、見たことのない問いでも効くか。

## Setup / 構成

- Embeddings and indexes stay on the PC (bge-m3 family embeddings; see Chen et al., 2024). Local models are served with a request queue that limits how many are loaded at once. / 埋め込みと索引は端末内。読み込むモデル数を制限する順番待ちつきで提供。
- Questions and answers come from my own history: the title of an issue is the question, and the indexed files changed by the pull request that closed it are the answer. Files that most pull requests touch are removed from the answers, and repositories holding personal data are excluded. This gives labelled pairs without writing them by hand. / 問いと正解は自分の履歴から作る(Issue の題 = 問い、それを閉じた PR が変えた索引内のファイル = 正解)。多くの PR が触るファイルは正解から外し、個人データの repo は除く。
- Metrics: MRR (primary), hit@1, hit@5 and nDCG@10. / 主指標は MRR。

## Pre-registered test on unseen pairs / 事前登録した検定

Two changes had looked promising on earlier splits: (H1) rewriting the question with a learned adapter, and (H2) a learned router that mixes repository-level and global results. Before building any new pairs, the hypotheses, the test, the correction and the decision rule were committed:

- test: two-sided sign-flip permutation at **repository** level (questions from one repository are not independent), 20,000 permutations; 95% bootstrap intervals (10,000 resamples); Holm correction over the two hypotheses; smallest effect of interest 0.02 MRR. / repo 単位の符号反転(両側)、bootstrap 95% 区間、2 仮説の Holm 補正。
- adopt only if the repository-level interval excludes 0 **and** the Holm-adjusted p < 0.05 **and** the latency and storage cost are acceptable. / 区間の下限 > 0・補正後 p < 0.05・費用が見合う、の全部で採用。

The new set had 57 pairs from 19 repositories, with no overlap with the 704 pairs used earlier.
新しい組は 19 repo の 57 組で、それまでの 704 組と重ならない。

| Hypothesis / 仮説 | Baseline MRR | Changed MRR | Δ MRR (repo-level 95% CI) | Holm p | Wins / ties / losses | Decision / 判定 |
|---|---:|---:|---|---:|---|---|
| H1 question adapter (scoped) / 問いの変換 | 0.675 | 0.667 | −0.009 (−0.040 to +0.035) | 0.68 | 8 / 40 / 9 | Rejected / 不採用 |
| H2 learned router (global) / 学習した振り分け | 0.430 | 0.465 | +0.036 (+0.005 to +0.058) | 0.047 | 11 / 45 / 1 | Statistically passed, **not adopted** / 統計は通過、未採用 |

- H2 passed the statistical bar narrowly but failed the cost bar: the production path had no stage for it and its added latency was not yet measured, so the default was not changed. / H2 は統計の条件を僅差で通ったが、費用の条件(本番に段が無い・遅延未測定)を満たさず、既定は変えていない。
- Power was low: with the earlier effect sizes, 57 pairs gives 9–21% power; about 400 (H1) and 630 (H2) pairs would be needed. A null result here means "too small to see at this size", not "no effect". / 検出力は 9〜21%。H1 で約400組、H2 で約630組が必要。

## A rule that measured almost nothing / ほとんど測れなかった規則

Adding a repository to the search when its name appears in the question seemed obvious. Measured: only 11 of 473 training titles (2.3%), 2 of 231 evaluation titles and 0 of 57 new titles contain a repository name, because issue titles rarely name their own repository. The rule is kept (it never fired wrongly in 13 matches) but its benefit cannot be shown with these questions, and it adds about 11 seconds per extra search on this CPU.
問いに repo 名があればその repo も検索する規則は、題に名前を含む組が学習用 2.3%・評価用 2/231・新 0/57 しかなく、効果をほとんど測れなかった。誤一致は 0/13。1 回の追加検索で約 11 秒かかる。

## A local LLM as a measuring instrument / 計測器としてのローカルLLM

For a story-driven game, the question was whether six characters have distinct voices. A local model (temperature 0, fixed prompt) was shown twelve anonymised lines and asked who speaks each one; the score is the number of correct guesses. LLM judges are known to carry biases (Zheng et al., 2023), so the instrument was frozen before the rewrite and only the lines were changed.
物語のゲームで、6 人の口調が書き分けられているかを測った。名前を伏せた 12 行の話者をローカルモデル(温度 0、固定の指示)に当てさせる。LLM の判定には偏りがあるので、測り方は書き直しの前に固定し、変えたのは台詞だけ。

| Seed (which 12 lines) / 選ぶ行の seed | 20261208 | 11 | 7 | 3 | 42 | 5 | 9 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Before rewrite / 書き直す前 | 12 | 8 | 6 | 7 | — | — | — |
| After rewrite / 書き直した後 | 10 | 12 | 12 | 10 | 10 | 12 | 10 |

- The first score (12/12 on one seed) looked like success; other seeds showed 6–8, so the single-seed result was over-fitted to one draw of lines. / 1 つの seed の 12/12 は偶然の当たりで、他の seed では 6〜8 だった。
- After rewriting 23 lines against a written voice guide, every seed scored at least 10 (mean 10.86). Seeds 5 and 9 were not run until the end, as a guard against tuning to the seeds already seen. / 口調の規則に沿って 23 行を書き直し、全 seed で 10 以上。seed 5 と 9 は最後まで使わずに残した。
- Limit: this shows the lines are distinguishable to one model, not that human readers find the voices distinct. / 1 つのモデルに区別できることを示すだけで、人の読者の評価ではない。

## References / 参考文献

- Chen, J. et al. (2024). *BGE M3-Embedding: Multi-Lingual, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation.* [arXiv:2402.03216](https://arxiv.org/abs/2402.03216)
- Zheng, L. et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* NeurIPS 2023 Datasets and Benchmarks. [arXiv:2306.05685](https://arxiv.org/abs/2306.05685)
- Holm, S. (1979). A simple sequentially rejective multiple test procedure. *Scandinavian Journal of Statistics*, 6(2), 65–70.
- Efron, B. (1979). Bootstrap methods: another look at the jackknife. *The Annals of Statistics*, 7(1), 1–26.
