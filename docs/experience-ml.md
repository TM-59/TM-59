# Generative and classical ML / 生成モデルと機械学習

## 1. Film-like first-person shots from open-weight video models / 公開重みの動画モデルで映画的な一人称の絵

**Question / 問い:** For a game built on first-person stunt shots, can an open-weight video model reach the look of commercial video generators, under three constraints: the output may ship in a product, no new paid account, and a fixed GPU budget on rented notebook GPUs?
一人称のスタントの絵を土台にするゲームで、公開重みの動画モデルが商用の動画生成の見え方に届くか。制約は、出力を製品に入れられる・新規の有料登録をしない・借りる GPU の予算を固定、の 3 つ。

### Model choice / モデルの選定

Licences were read from the official model cards on the day of use (2026-12-08).
ライセンスは使う日に公式のモデルカードで確かめた。

| Model / モデル | Licence / ライセンス | Decision / 判定 | Reason / 理由 |
|---|---|---|---|
| Wan 2.2 TI2V-5B | Apache-2.0; no claim on outputs / 出力に権利を主張しない | **Used** / 採用 | Fits a 24 GB L4; 720p at 24 fps / L4 に載る |
| Wan 2.2 A14B | Apache-2.0 | Not tried / 未試行 | Needs about 80 GB of GPU memory / 約 80GB が要る |
| LTX-Video | Open-weights licence; paid commercial licence above an annual revenue threshold / 一定の年商を超えると有料 | Not used / 不採用 | Licence condition; frequent identity drift in earlier tests / 条件と、以前の試験での別人化 |
| HunyuanVideo | Community licence excluding some regions / 一部地域を除外 | Not used / 不採用 | Cannot ship to all regions / 全地域に出せない |

### Acceptance per round / 回ごとの採用

Every clip was reviewed as a sheet of frames before use. A clip was rejected when hands, wheels or buildings broke, when the shot left the first-person view, or when success and failure could not be told apart.
すべての動画をコマの一覧で見てから使った。手・車輪・建物の崩れ、一人称が保てない、成功と失敗が絵で区別できない物は不採用。

| Round / 回 | Generated / 生成 | Accepted / 採用 | Main reasons for rejection / 主な不採用の理由 | Change for the next round / 次の回の変更 |
|---|---:|---:|---|---|
| 1 | 6 | 6 | — (two scenes) | — |
| 2 | 11 | 3 | View switched to a third person; the performer's own face appeared / 三人称への切り替わり、本人の顔 | Prompt keeps first person and "only my hands"; two seeds per shot / 一人称と自分の手だけを指示、seed を 2 つ |
| 3 | 16 | 3 | "Falling" was drawn as a second, empty motorbike; obstacle vanished at the decision frame / 転倒を無人の別のバイクで描く | Failure redesigned as "blocked and engulfed" / 失敗を「塞がれて呑まれる」型に |
| 4 | 21 | 9 | Crossing walkway drawn along the travel direction; a night-to-dawn lighting jump / 横切る物が進行方向に伸びる、光の跳び | Night-only prompt fixed the lighting jump / 夜を固定して光の跳びを解消 |
| 5 | 10 | 0 | Both new approach clips repeated the orientation failure (5 of 5 attempts over rounds 4–5; the 8 follow-up clips were not reviewed) / 向きの失敗が再発(4〜5 回目で計 5 回中 5 回。続きの 8 本は見ていない) | Generate the first frame with an image model, check its orientation, then animate it (image-to-video) / 先に画像で向きを決めて動画にする |
| **Total / 計** | **64** | **21 (33%)** | | |

- The decisive finding was a **systematic** failure, not noise: objects that should cross the view were always laid out along the direction of travel (5 of 5 attempts over rounds 4–5). Rewording the prompt did not change it, so the fix moved to a different control (image-to-video). Whether that fixes it is not yet measured. / 決め手は偶然ではなく系統的な失敗(5回中5回)だった。言い換えでは変わらず、制御の方法を替えた。効果は未測定。
- Cost: the A100 rendered a 73-frame clip in about 166 s against about 660 s on the L4 (≈4×), but A100 allocation was refused more often than not; rounds were planned to finish on an L4. / A100 は L4 の約 4 倍速いが確保を断られることが多く、L4 で終わる計画にした。

### Image model for game art / ゲームの原画の画像モデル

FLUX.2 klein 4B (Apache-2.0, not gated) was used for scene art, battle backgrounds, map cards and walking poses. Excluded: FLUX.1 schnell (gated), FLUX.1 dev and FLUX.2 klein 9B (non-commercial), SD 3.5 Large (revenue cap, gated). Of 53 images in the first batch, those whose ink line and colour did not match the existing character sheet were rejected; in a later portrait batch, 2 of 13 were accepted after the first attempt changed a character's hair colour and lost her signature cloak.
FLUX.2 klein 4B を使い、同意制・商用不可・売上上限のあるモデルは除外。画風が既存の原画と揃わない物は不採用。肖像は 13 枚中 2 枚を採用(最初の回は髪の色と肩掛けが変わり別人に見えた)。

## 2. Model lifecycle with MLflow / MLflow によるモデルの一生

**Question / 問い:** Can a full train → register → serve → monitor loop run on CPU only, both locally and on Databricks Free Edition?
学習 → 登録 → 推論 → 監視の一巡を、CPU だけで手元と Databricks Free Edition の両方で回せるか。

| Task / 課題 | Data / データ | Model / モデル | Result / 結果 | Time / 時間 |
|---|---|---|---|---|
| Tabular classification / 表の分類 | scikit-learn breast cancer, 455 train / 114 test | Logistic regression (champion) | accuracy 0.991, F1 0.993, ROC AUC 0.9997 | 0.8 s (all candidates) |
| | | Histogram gradient boosting | accuracy 0.974, F1 0.979, ROC AUC 0.9987 | |
| Image classification / 画像の分類 | Fashion-MNIST subset, 6,000 train / 1,000 test | Small neural network, 3 epochs, 2 CPU threads | accuracy 0.792, weighted F1 0.783 | 1.3 s |
| Drift monitoring / ずれの監視 | Same tabular features | Population Stability Index, alert at PSI ≥ 0.25 on ≥ 3 features | normal batch: 0 features drifted (max 0.13); shifted batch: 30 drifted, alert raised | — |

- The champion was chosen by ROC AUC and registered under an alias, so serving follows the alias instead of a version number. / 採用モデルは ROC AUC で選び、別名で登録して推論は別名を参照。
- On Databricks Free Edition the same bundle validated, deployed and ran (training run 143 s, monitoring run 65 s), with schedules declared but paused. / Free Edition でも同じ構成が通った(学習 143 秒、監視 65 秒)。定期実行は宣言して停止。
- Limit: these are small public datasets chosen to exercise the pipeline, not to compete on accuracy. / 精度を競う物ではなく、一巡を確かめるための小さな公開データ。

## 3. Reasoning beyond correlation / 相関の先の推論

A command-line checker writes propositions as SMT-LIB and asks Z3 for satisfiability, contradiction, entailment and counterexamples. Causal claims carry a label for the kind of evidence: correlation, prediction (Granger tests) or intervention (identification by adjustment sets). A claim with too few points or no documented causal graph is reported as undetermined rather than guessed.
命題を SMT-LIB で書き Z3 で検査する。因果の主張には相関・予測(グレンジャー検定)・介入(調整集合による識別)のどれの根拠かを付け、点が足りない・因果の図の出典が無い物は「未確定」と返す。

## References / 参考文献

- Wan Team (2025). *Wan: Open and Advanced Large-Scale Video Generative Models.* [arXiv:2503.20314](https://arxiv.org/abs/2503.20314)
- Xiao, H., Rasul, K., & Vollgraf, R. (2017). *Fashion-MNIST: a Novel Image Dataset for Benchmarking Machine Learning Algorithms.* [arXiv:1708.07747](https://arxiv.org/abs/1708.07747)
- de Moura, L., & Bjørner, N. (2008). Z3: An Efficient SMT Solver. *TACAS 2008*, LNCS 4963, 337–340.
- Granger, C. W. J. (1969). Investigating Causal Relations by Econometric Models and Cross-spectral Methods. *Econometrica*, 37(3), 424–438.
- Pearl, J. (2009). *Causality: Models, Reasoning, and Inference* (2nd ed.). Cambridge University Press.
