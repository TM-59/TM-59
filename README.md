# TM-59

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-assets/brand/hero-dark.svg?v=9e97e12a90">
  <img src="profile-assets/brand/hero-light.svg?v=fb5b4d59d0" alt="TM-59: software, infrastructure and AI. Four signal lanes: local retrieval, infrastructure, physics in C and games" width="1200">
</picture>

<p>
<a href="https://math.cloud-tm.com/"><img src="profile-assets/brand/badge-math.svg?v=5cf20d8880" alt="Math Practice" height="32" width="184"></a>
<a href="https://soraniwa.cloud-tm.com/"><img src="profile-assets/brand/badge-soraniwa.svg?v=a0594388d2" alt="Soraniwa" height="32" width="144"></a>
<a href="#physics-simulators-in-c--c言語の物理シミュレータ"><img src="profile-assets/brand/badge-physics.svg?v=85a02ac47a" alt="Physics in C" height="32" width="160"></a>
<a href="skills"><img src="profile-assets/brand/badge-skills.svg?v=88559142b9" alt="Skills" height="32" width="112"></a>
</p>

<table><tr>
<td width="33%" align="center" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-assets/brand/scene-index-dark.svg?v=20d82d7a64">
  <img src="profile-assets/brand/scene-index-light.svg?v=004ce3fbb4" alt="Isometric towers of a local index; one lit tower sends a beam to a document card" width="260">
</picture>
</td>
<td width="33%" align="center" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-assets/brand/scene-orbit-dark.svg?v=f3c56ae3dd">
  <img src="profile-assets/brand/scene-orbit-light.svg?v=5f7ab9715d" alt="A shaded planet over a perspective grid with a moon passing behind and in front" width="260">
</picture>
</td>
<td width="33%" align="center" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-assets/brand/scene-island-dark.svg?v=2f92649b3b">
  <img src="profile-assets/brand/scene-island-light.svg?v=0d6c4977e1" alt="An isometric voxel island with water, a tree, a flag and a hopping character" width="260">
</picture>
</td>
</tr></table>

<img src="profile-assets/brand/divider.svg?v=78ab0669a7" alt="" width="100%">

## Engineering / 開発領域

Six areas of work and the tools each runs on. / 6 つの領域と、それを動かす道具。

<p>
<picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/area-cloud-infrastructure-dark.svg?v=13f7bb470e"><img src="profile-assets/cards/area-cloud-infrastructure-light.svg?v=ea19db5cdf" alt="Cloud infrastructure / インフラ開発: Terraform · Azure · Cloudflare" width="272"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/area-reliability-operations-dark.svg?v=77ad11f97b"><img src="profile-assets/cards/area-reliability-operations-light.svg?v=5d476fce94" alt="Reliability & operations / 運用保守: Linux · Python · GitHub Actions" width="272"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/area-generative-ai-engineering-dark.svg?v=9a83ba3cca"><img src="profile-assets/cards/area-generative-ai-engineering-light.svg?v=9523ee8f5b" alt="Generative AI engineering / 生成AI活用・開発: Claude Code · Codex · Ollama · RAG" width="272"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/area-machine-learning-mlops-dark.svg?v=ab53c420b2"><img src="profile-assets/cards/area-machine-learning-mlops-light.svg?v=ddd6f6f480" alt="Machine learning & MLOps / 機械学習・モデル運用: PyTorch · scikit-learn · MLflow · Databricks" width="272"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/area-application-api-engineering-dark.svg?v=3ea134ef15"><img src="profile-assets/cards/area-application-api-engineering-light.svg?v=9aa79dda95" alt="Application & API engineering / アプリケーション・API開発: TypeScript · React · Python · SQL" width="272"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/area-systems-performance-dark.svg?v=74224337a1"><img src="profile-assets/cards/area-systems-performance-light.svg?v=160aef3a3b" alt="Systems & performance / システム開発・性能改善: C++ · C# · WebAssembly · Unity" width="272"></picture>
</p>

<img src="profile-assets/brand/divider.svg?v=78ab0669a7" alt="" width="100%">

## Languages & activity / 言語と活動

Updated daily from owned repositories. / 所有リポジトリから毎日更新。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-assets/languages-dark.svg?v=4a9b73ae7a">
  <img src="profile-assets/languages-light.svg?v=652c30d92a" alt="Languages by code size" width="495">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-assets/contrib-3d-dark.svg?v=c6ba1c8665">
  <img src="profile-assets/contrib-3d-light.svg?v=899dc30db1" alt="3D contribution graph" width="840">
</picture>

<img src="profile-assets/brand/divider.svg?v=78ab0669a7" alt="" width="100%">

## Local document retrieval / ローカル文書検索

Start with scoped evidence, then check the current source. / 範囲を絞って根拠を探し、現在の原文と照合。

- **Evaluation:** sqlite-vec / pgvector and bge-m3 / Qwen3 Embedding, compared with the same documents and questions. / 同じ文書・問いでDBとモデルを比較。
- **Operation:** hash-based incremental updates, a daily timer and source freshness checks. / 差分更新・日次実行・原文の更新確認。
- **Privacy:** documents, embeddings and indexes stay on the PC. / 文書・埋め込み・索引はPC内で保持。

<details>
<summary>How a question is answered / 問いに答えるまで</summary>

```mermaid
flowchart LR
  A["Owned documents / 自分の文書"] --> B["Local embeddings / 端末内で埋め込み"]
  B --> C["Local index / 端末内の索引"]
  Q["Question + scope / 問いと範囲"] --> C
  C --> D["Source file + lines / 根拠のファイルと行"]
  D --> E["Verify current source / 現在の原文を確認"]
```

</details>

## Projects in progress / 進行中のプロジェクト

Not finished yet, so not claimed above. / 未完のため、上では成果に数えない。

- Web & APIs / Web・API
- Local AI & OCR / 検索・文字認識
- Training → registry → inference / 学習から推論

<img src="profile-assets/brand/divider.svg?v=78ab0669a7" alt="" width="100%">

## Physics simulators in C / C言語の物理シミュレータ

Interactive models, tested against theory. / 操作して観察、理論と照合。

<table>
<tr>
<td align="center" valign="middle"><a href="https://github.com/TM-59/current-swimmer"><img alt="Fluid dynamics / 流体力学" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-current-swimmer.gif" width="250"></a></td>
<td align="center" valign="middle"><a href="https://github.com/TM-59/lift-pilot"><img alt="Flight dynamics / 飛行力学" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-lift-pilot.gif" width="250"></a></td>
<td align="center" valign="middle"><a href="https://github.com/TM-59/gravity-well"><img alt="Gravity and orbits / 重力・軌道" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-gravity-well.gif" width="250"></a></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/TM-59/current-swimmer"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/physics-current-swimmer-dark.svg?v=2eab69e852"><img src="profile-assets/cards/physics-current-swimmer-light.svg?v=d00877818e" alt="current-swimmer: Steer a swimmer through a Stable Fluids flow and watch its wake. 水中の生物を操作し、後流を観察。" width="250"></picture></a></td>
<td valign="top"><a href="https://github.com/TM-59/lift-pilot"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/physics-lift-pilot-dark.svg?v=77ffdfe3d0"><img src="profile-assets/cards/physics-lift-pilot-light.svg?v=66425591f0" alt="lift-pilot: Fly a glider with stall; the phugoid period matches Lanchester's formula. 滑空機を操縦。フゴイド周期が理論式と一致。" width="250"></picture></a></td>
<td valign="top"><a href="https://github.com/TM-59/gravity-well"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/physics-gravity-well-dark.svg?v=15587e15a3"><img src="profile-assets/cards/physics-gravity-well-light.svg?v=6d72705737" alt="gravity-well: Pilot a spacecraft; the Hohmann transfer reproduces the textbook delta-v. 探査機を操作。ホーマン遷移が理論値どおり。" width="250"></picture></a></td>
</tr>
<tr>
<td align="center" valign="middle"><a href="https://github.com/TM-59/time-rider"><img alt="Special relativity / 特殊相対論" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-time-rider.gif" width="250"></a></td>
<td align="center" valign="middle"><a href="https://github.com/TM-59/quantum-wave-hopper"><img alt="Quantum mechanics / 量子力学" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-quantum-wave-hopper.gif" width="250"></a></td>
<td align="center" valign="middle"><a href="https://github.com/TM-59/field-ripple"><img alt="Field theory / 場の理論" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-field-ripple.gif" width="250"></a></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/TM-59/time-rider"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/physics-time-rider-dark.svg?v=445b009a0c"><img src="profile-assets/cards/physics-time-rider-light.svg?v=5b9ab25730" alt="time-rider: Ride a 1 g rocket to 4.2 ly: 3.53 yr on board, 5.82 yr on Earth. 1 g で 4.2 光年。船内 3.53 年、地球 5.82 年。" width="250"></picture></a></td>
<td valign="top"><a href="https://github.com/TM-59/quantum-wave-hopper"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/physics-quantum-wave-hopper-dark.svg?v=5addefaf71"><img src="profile-assets/cards/physics-quantum-wave-hopper-light.svg?v=0b0f4b606c" alt="quantum-wave-hopper: Tune a barrier for a wave packet; tunnelling matches theory within 0.3%. 障壁を操作。トンネル透過率が理論と 0.3% 以内。" width="250"></picture></a></td>
<td valign="top"><a href="https://github.com/TM-59/field-ripple"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/physics-field-ripple-dark.svg?v=cf914f9d43"><img src="profile-assets/cards/physics-field-ripple-light.svg?v=610339faea" alt="field-ripple: Push a sine-Gordon kink; it contracts like a relativistic particle. 場のキンクを押す。ローレンツ収縮を確認。" width="250"></picture></a></td>
</tr>
</table>

## Science, math & engineering in C / C言語の科学・数学・工学

One model per repository, checked against theory by its tests. / 各 repo の模型を試験で理論と照合。

### Science / 科学

<p>
<a href="https://github.com/TM-59/entropy-lattice"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-entropy-lattice-dark.svg?v=15e5c19b65"><img src="profile-assets/cards/model-entropy-lattice-light.svg?v=880497deb5" alt="entropy-lattice: Thermodynamics & statistical mechanics / 熱力学・統計力学. Ising lattice: Binder-cumulant crossing at T = 2.2593 vs the exact T_c = 2.2692 (0.44 %). イジング模型。Binder キュムラントの交点 T = 2.2593、厳密な T_c = 2.2692(差 0.44 %)。" width="408"></picture></a>
<a href="https://github.com/TM-59/wave-bench"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-wave-bench-dark.svg?v=642f432dbb"><img src="profile-assets/cards/model-wave-bench-light.svg?v=7b7e256ec2" alt="wave-bench: Waves & optics / 波動・光学. Fermat's least optical path reproduces Snell's law to 5.6 × 10⁻⁸. 最小光路(フェルマーの原理)がスネルの法則と 5.6 × 10⁻⁸ 以内で一致。" width="408"></picture></a>
<a href="https://github.com/TM-59/reaction-flask"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-reaction-flask-dark.svg?v=796a77bc73"><img src="profile-assets/cards/model-reaction-flask-light.svg?v=7edf1a16de" alt="reaction-flask: Chemical kinetics / 化学・反応速度論. First-order half-life 2.3104906019 s from every start, equal to ln 2 / k within 6.7 × 10⁻¹³. 一次反応の半減期 2.3104906019 s が初濃度によらず ln 2 / k と一致。" width="408"></picture></a>
<a href="https://github.com/TM-59/living-pattern"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-living-pattern-dark.svg?v=b5d991c0aa"><img src="profile-assets/cards/model-living-pattern-light.svg?v=281e395ead" alt="living-pattern: Population biology / 生物学・個体群動態. Lotka–Volterra period 7.695299783 vs 2π/√(αγ) = 7.695298981 at small amplitude. 捕食・被食の小振動の周期 7.695299783、理論 7.695298981。" width="408"></picture></a>
</p>

### Mathematics / 数学

<p>
<a href="https://github.com/TM-59/phase-portrait"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-phase-portrait-dark.svg?v=287cbc048c"><img src="profile-assets/cards/model-phase-portrait-light.svg?v=db540c311b" alt="phase-portrait: Analysis & Fourier series / 解析学・フーリエ級数. Gibbs overshoot 0.089489914 of the jump at n = 1000 vs Si(π)/π − 1/2 = 0.089489872. ギブズ現象の行き過ぎ 0.089489914、理論 0.089489872(n = 1000)。" width="408"></picture></a>
<a href="https://github.com/TM-59/matrix-bench"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-matrix-bench-dark.svg?v=26329dcf6e"><img src="profile-assets/cards/model-matrix-bench-light.svg?v=fca702ff20" alt="matrix-bench: Linear algebra & numerics / 線形代数・数値解析. Power iteration: the Rayleigh-quotient error shrinks by 0.489450 per step vs r² = 0.49. べき乗法のレイリー商の誤差の縮小率 0.489450、理論 r² = 0.49。" width="408"></picture></a>
<a href="https://github.com/TM-59/random-walk"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-random-walk-dark.svg?v=caa515d912"><img src="profile-assets/cards/model-random-walk-light.svg?v=4111b4ff4a" alt="random-walk: Probability / 確率論. Law of large numbers: log RMS deviation against log n has slope −0.5023, −0.4990, −0.5034 vs −1/2. 大数の法則。標準偏差の傾き −0.5023・−0.4990・−0.5034、理論 −1/2。" width="408"></picture></a>
<a href="https://github.com/TM-59/geodesic-atlas"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-geodesic-atlas-dark.svg?v=14e6a72c3d"><img src="profile-assets/cards/model-geodesic-atlas-light.svg?v=223a290bd4" alt="geodesic-atlas: Differential geometry / 微分幾何学. Gaussian curvature on the torus's inner equator −1.000000014 vs −1/(r(R − r)) = −1. トーラスの内側の赤道のガウス曲率 −1.000000014、理論 −1。" width="408"></picture></a>
<a href="https://github.com/TM-59/number-garden"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-number-garden-dark.svg?v=b4907c73a2"><img src="profile-assets/cards/model-number-garden-light.svg?v=3c372d04d5" alt="number-garden: Number theory / 数論. Sieve count π(10⁸) = 5761455 equals the table; π(x)/li(x) = 0.999869082, tending to 1. 篩で π(10⁸) = 5761455。π(x)/li(x) = 0.999869082(素数定理)。" width="408"></picture></a>
<a href="https://github.com/TM-59/graph-bench"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-graph-bench-dark.svg?v=6a3a27d9a6"><img src="profile-assets/cards/model-graph-bench-light.svg?v=1f6df8bc04" alt="graph-bench: Graphs & optimisation / グラフ・最適化. Dijkstra and Bellman–Ford match Floyd–Warshall to 3.4 × 10⁻¹⁶ on random graphs. ダイクストラ法・ベルマン–フォード法が全点対の最短路と 3.4 × 10⁻¹⁶ 以内で一致。" width="408"></picture></a>
</p>

### Engineering / 工学

<p>
<a href="https://github.com/TM-59/beam-bench"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-beam-bench-dark.svg?v=2dab991018"><img src="profile-assets/cards/model-beam-bench-light.svg?v=c5c84858f3" alt="beam-bench: Structural mechanics / 材料力学・構造. Cantilever tip deflection 13.334000 mm vs PL³/(3EI) = 13.333333 mm. 片持ち梁の先端のたわみ 13.334000 mm、理論 13.333333 mm。" width="408"></picture></a>
<a href="https://github.com/TM-59/feedback-lab"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-feedback-lab-dark.svg?v=eda9e376c9"><img src="profile-assets/cards/model-feedback-lab-light.svg?v=818f43a68d" alt="feedback-lab: Control engineering / 制御工学. Step-response overshoot for ζ = 0.1–0.9 within 8.6 × 10⁻¹¹ of exp(−ζπ/√(1 − ζ²)). 2 次系のステップ応答の行き過ぎ量が理論式と 8.6 × 10⁻¹¹ 以内。" width="408"></picture></a>
<a href="https://github.com/TM-59/arm-planner"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-arm-planner-dark.svg?v=3a4d3d84cd"><img src="profile-assets/cards/model-arm-planner-light.svg?v=790a5e0020" alt="arm-planner: Robotics / ロボット工学. Two-link arm reach within 4.4 × 10⁻¹⁶ m of the law of cosines, never outside [0.4, 1.6] m. 2 リンクの腕の到達距離が余弦定理と 4.4 × 10⁻¹⁶ m 以内。" width="408"></picture></a>
<a href="https://github.com/TM-59/circuit-bench"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-circuit-bench-dark.svg?v=bbca2e390f"><img src="profile-assets/cards/model-circuit-bench-light.svg?v=d5f1c93c17" alt="circuit-bench: Circuit analysis / 電気回路. R–2R ladder node voltages within 4.4 × 10⁻¹⁷ E of E / 2^(k−1). R–2R ラダーの節点電圧が E / 2^(k−1) と 4.4 × 10⁻¹⁷ E 以内。" width="408"></picture></a>
<a href="https://github.com/TM-59/signal-bench"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-signal-bench-dark.svg?v=dbd5b4fb51"><img src="profile-assets/cards/model-signal-bench-light.svg?v=948cb11cef" alt="signal-bench: Signal processing / 信号処理. Spectral peak at the predicted alias for 3073 of 3073 tones; between bins, within 0.016 bin. 3073 音すべてでスペクトルの山が予測したエイリアスの位置。ビンの間でも 0.016 ビン以内。" width="408"></picture></a>
<a href="https://github.com/TM-59/heat-flow"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-heat-flow-dark.svg?v=9af77e0d93"><img src="profile-assets/cards/model-heat-flow-light.svg?v=12e683e402" alt="heat-flow: Heat transfer / 伝熱工学. Composite-wall heat flux 8.433960749 W/m², equal to the series-resistance network. 複合壁の熱流束 8.433960749 W/m² が熱抵抗の直列の式と一致。" width="408"></picture></a>
<a href="https://github.com/TM-59/queue-bench"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-queue-bench-dark.svg?v=0caf922609"><img src="profile-assets/cards/model-queue-bench-light.svg?v=da13bac86e" alt="queue-bench: Queueing & systems / 待ち行列・システム. M/M/1 at ρ = 0.9: mean time in system 9.899 ± 0.300 vs 1/(μ − λ) = 10. M/M/1(ρ = 0.9)の平均滞在時間 9.899 ± 0.300、理論 10。" width="408"></picture></a>
<a href="https://github.com/TM-59/traffic-flow"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/model-traffic-flow-dark.svg?v=f42c2aabeb"><img src="profile-assets/cards/model-traffic-flow-light.svg?v=7396362b7b" alt="traffic-flow: Traffic engineering / 交通工学. Godunov shock speed −16.66715 km/h vs (q₂ − q₁)/(k₂ − k₁) = −16.66667 km/h. 衝撃波の速さ −16.66715 km/h、理論 −16.66667 km/h。" width="408"></picture></a>
</p>

## Live products / 公開中のサービス

Two public services you can open now. / いま開ける 2 つのサービス。

<table><tr>
<td width="50%" valign="top"><a href="https://math.cloud-tm.com/"><img src="https://github.com/TM-59/TM-59/releases/download/showcase/profile-math.png" alt="Math Practice" width="420"></a></td>
<td width="50%" valign="top"><a href="https://soraniwa.cloud-tm.com/"><img src="https://github.com/TM-59/TM-59/releases/download/showcase/profile-sound.png" alt="Soraniwa" width="420"></a></td>
</tr></table>

<p>
<a href="https://math.cloud-tm.com/"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/service-math-dark.svg?v=85ffbe64f5"><img src="profile-assets/cards/service-math-light.svg?v=7aea6f99cf" alt="Math Practice / 数学演習: Interactive practice and guided learning / 問題演習と基礎からの学習" width="408"></picture></a>
<a href="https://soraniwa.cloud-tm.com/"><picture><source media="(prefers-color-scheme: dark)" srcset="profile-assets/cards/service-sound-dark.svg?v=9bd1bc6c2d"><img src="profile-assets/cards/service-sound-light.svg?v=3fcc986ab0" alt="Soraniwa / 環境音ミキサー: Ambient audio for focused work / 集中のための環境音ワークスペース" width="408"></picture></a>
</p>

<sub>Updated 2026-12-26 18:59 JST</sub>

<details>
<summary>Experience &amp; skills / 経歴とスキル</summary>

<!-- skills:start -->

## Experience / 経歴

| Period / 期間 | Type / 区分 | Industry / 業種業態 | Efficiency / 効率化 | Automation / 自動化 | ML | AI use / AI利用 |
|---|---|---|:-:|:-:|:-:|:-:|
| 2014-10〜2017-10 | 企業・研究 / Company or research | 学術研究 / Academic research | × | × | × | × |
| 2019-10〜2023-06 | 企業 / Company | 受託開発(業務システム) / Contract development (business systems) | ○ | ○ | × | × |
| 2023-07〜2023-09 | 企業 / Company | 金融(市場分析) / Finance (market analysis) | × | ○ | ○ | × |
| 2023-10〜2024-06 | 企業 / Company | 教育(EdTech) / Education (EdTech) | × | × | × | ○ |
| 2024-07〜2025-02 | 企業 / Company | メディア(動画) / Media (video) | ○ | × | ○ | × |
| 2024-09〜2025-03 | 企業 / Company | AI 基盤ソフトウェア / AI infrastructure software | ○ | ○ | ○ | × |
| 2025-04〜2025-12 | 企業 / Company | 契約・決済 / Contracts and payments | ○ | ○ | × | ○ |
| 2025-11〜2025-12 | 企業 / Company | 学術研究 / Academic research | ○ | × | × | × |
| 2026-01〜2026-05 | 企業 / Company | 人事・勤怠(HR SaaS) / HR and attendance (SaaS) | ○ | ○ | × | ○ |
| 2026-06〜2026-09 | 企業 / Company | 物流 / Logistics | × | ○ | × | ○ |
| — | 個人開発 / Personal | 開発・保守の基盤(AI エージェントの運用) / Dev and maintenance platform (AI agent operations) | ○ | ○ | × | ○ |
| — | 個人開発 / Personal | 開発・保守の基盤(ローカル LLM と検索) / Dev and maintenance platform (local LLM and retrieval) | ○ | ○ | ○ | ○ |
| — | 個人開発 / Personal | ゲーム / Games | ○ | ○ | × | ○ |
| — | 個人開発 / Personal | 教育・生活の Web サービス / Web services for learning and daily life | ○ | ○ | × | ○ |
| — | 個人開発 / Personal | 機械学習の運用の検証 / ML operations validation | ○ | ○ | ○ | ○ |
| — | 個人開発 / Personal | 判断の検査(論理・因果) / Decision checking (logic and causality) | ○ | × | ○ | ○ |
| — | 個人開発 / Personal | インフラ / Infrastructure | ○ | ○ | × | ○ |
| — | 個人開発 / Personal | 教育・学習(物理シミュレータ) / Learning (physics simulators) | ○ | × | × | ○ |

## Skills / スキル

Agent Skills (`SKILL.md`) for the languages, technologies and certifications used across this account: defaults, verification steps and pitfalls from real work. Format and rules: [spec](docs/spec.md) · [architecture](docs/architecture.md).
<sub>各言語・技術要素・資格を使いこなすための SKILL.md。既定の進め方・検証・落とし穴をまとめています。</sub>

### Languages / 言語

[Bash](skills/languages/bash/SKILL.md) · [C](skills/languages/c/SKILL.md) · [C++](skills/languages/cpp/SKILL.md) · [C# on .NET](skills/languages/csharp/SKILL.md) · [Dart and Flutter](skills/languages/dart/SKILL.md) · [Elixir, Phoenix and OTP](skills/languages/elixir/SKILL.md) · [Go](skills/languages/go/SKILL.md) · [Java](skills/languages/java/SKILL.md) · [JavaScript](skills/languages/javascript/SKILL.md) · [Julia](skills/languages/julia/SKILL.md) · [Kotlin (JVM)](skills/languages/kotlin/SKILL.md) · [PHP with Laravel](skills/languages/php/SKILL.md) · [Python](skills/languages/python/SKILL.md) · [R](skills/languages/r/SKILL.md) · [Ruby on Rails](skills/languages/ruby/SKILL.md) · [Rust](skills/languages/rust/SKILL.md) · [Swift (packages and command-line tools)](skills/languages/swift/SKILL.md) · [TypeScript](skills/languages/typescript/SKILL.md) · [Visual Basic .NET](skills/languages/vbnet/SKILL.md) · [x86-64 assembly (Linux, no libc)](skills/languages/x86-64-assembly/SKILL.md)

### Technologies / 技術

[Working with AI coding agents](skills/tech/ai-coding-agents/SKILL.md) · [Azure Static Web Apps](skills/tech/azure-static-web-apps/SKILL.md) · [Canvas 2D games](skills/tech/canvas-2d/SKILL.md) · [Chrome extensions (Manifest V3)](skills/tech/chrome-extension-mv3/SKILL.md) · [Cloudflare Pages (+ Functions, D1)](skills/tech/cloudflare-pages/SKILL.md) · [Databricks](skills/tech/databricks/SKILL.md) · [Dependabot at scale](skills/tech/dependabot/SKILL.md) · [Docker](skills/tech/docker/SKILL.md) · [GitHub Actions on a budget](skills/tech/github-actions/SKILL.md) · [Google Apps Script with clasp](skills/tech/google-apps-script/SKILL.md) · [Japanese open map data (GSI tiles, PLATEAU)](skills/tech/gsi-map-tiles/SKILL.md) · [Kubernetes](skills/tech/kubernetes/SKILL.md) · [Local RAG (embeddings + SQLite + local LLM)](skills/tech/local-rag/SKILL.md) · [MLflow](skills/tech/mlflow/SKILL.md) · [Numerical simulation](skills/tech/numerical-simulation/SKILL.md) · [OCR pipelines](skills/tech/ocr/SKILL.md) · [Ollama (local LLMs)](skills/tech/ollama/SKILL.md) · [Playwright](skills/tech/playwright/SKILL.md) · [PostgreSQL](skills/tech/postgresql/SKILL.md) · [PyTorch (CPU-first)](skills/tech/pytorch/SKILL.md) · [Raylib-cs (C# desktop games)](skills/tech/raylib-cs/SKILL.md) · [raylib + Emscripten](skills/tech/raylib-emscripten/SKILL.md) · [React + Vite](skills/tech/react-vite/SKILL.md) · [Service worker and offline use](skills/tech/service-worker-offline/SKILL.md) · [Streamlit dashboards](skills/tech/streamlit/SKILL.md) · [Terraform](skills/tech/terraform/SKILL.md) · [Three.js](skills/tech/threejs/SKILL.md) · [Unity](skills/tech/unity/SKILL.md) · [Vitest](skills/tech/vitest/SKILL.md) · [Web Audio (synthesised sound and music)](skills/tech/web-audio/SKILL.md) · [WebAuthn passkeys](skills/tech/webauthn-passkeys/SKILL.md)

### Certifications / 資格

[AWS Certified Cloud Practitioner (CLF-C02)](skills/certs/aws-cloud-practitioner/SKILL.md) · [AWS Certified Solutions Architect – Associate (SAA-C03)](skills/certs/aws-solutions-architect-associate/SKILL.md) · [Databricks Certified Machine Learning Associate](skills/certs/databricks-ml-associate/SKILL.md) · [ISACA Advanced in AI Security Management (AAISM)](skills/certs/isaca-aaism/SKILL.md) · [ITIL Foundation (Version 5)](skills/certs/itil-foundation/SKILL.md) · [行政書士試験](skills/certs/jp-administrative-scrivener/SKILL.md) · [電験三種(第三種電気主任技術者試験)](skills/certs/jp-electrical-engineer-3/SKILL.md) · [社会保険労務士試験(社労士)](skills/certs/jp-labor-social-security-attorney/SKILL.md) · [弁理士試験](skills/certs/jp-patent-attorney/SKILL.md) · [技術士 第一次試験(情報工学部門を中心に)](skills/certs/jp-pe-first/SKILL.md) · [技術士 第二次試験(情報工学部門)](skills/certs/jp-pe-second-info/SKILL.md) · [宅地建物取引士試験(宅建)](skills/certs/jp-real-estate-broker/SKILL.md) · [情報処理安全確保支援士試験(SC)](skills/certs/jp-registered-security-specialist/SKILL.md) · [中小企業診断士試験](skills/certs/jp-sme-consultant/SKILL.md) · [統計検定 2 級](skills/certs/jp-stats-grade-2/SKILL.md) · [統計検定 3 級](skills/certs/jp-stats-grade-3/SKILL.md) · [統計検定 準 1 級](skills/certs/jp-stats-grade-pre1/SKILL.md) · [NVIDIA-Certified Associate: AI Infrastructure and Operations (NCA-AIIO)](skills/certs/nvidia-nca-aiio/SKILL.md) · [NVIDIA-Certified Associate: Generative AI LLMs (NCA-GENL)](skills/certs/nvidia-nca-genl/SKILL.md) · [HashiCorp Certified: Terraform Associate (004)](skills/certs/terraform-associate/SKILL.md)

<!-- skills:end -->

</details>
