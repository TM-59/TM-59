# TM-59

<img src="https://github.com/TM-59/TM-59/releases/download/showcase/profile-hero.png" alt="Connected architectural islands in teal and amber" width="1200">

**Software · Infrastructure · AI** / 開発・基盤・AI

## Engineering / 開発領域

<table>
<tr>
<td width="33%" align="center" valign="top"><img src="https://github.com/TM-59/TM-59/releases/download/showcase/profile-cloud.png" alt="Cloud infrastructure" width="96"><br><strong>Cloud infrastructure</strong><br><sub>インフラ開発</sub><br>Provision & reconcile / 構築・整合</td>
<td width="33%" align="center" valign="top"><img src="https://github.com/TM-59/TM-59/releases/download/showcase/profile-operations.png" alt="Reliability & operations" width="96"><br><strong>Reliability & operations</strong><br><sub>運用保守</sub><br>Monitor & repair / 監視・修復</td>
<td width="33%" align="center" valign="top"><img src="https://github.com/TM-59/TM-59/releases/download/showcase/profile-ai.png" alt="Generative AI engineering" width="96"><br><strong>Generative AI engineering</strong><br><sub>生成AI活用・開発</sub><br>Local retrieval / 検索・根拠照合</td>
</tr>
<tr>
<td width="33%" align="center" valign="top"><img src="https://github.com/TM-59/TM-59/releases/download/showcase/profile-ml.png" alt="Machine learning & MLOps" width="96"><br><strong>Machine learning & MLOps</strong><br><sub>機械学習・モデル運用</sub><br>Train & serve / 学習・推論</td>
<td width="33%" align="center" valign="top"><img src="https://github.com/TM-59/TM-59/releases/download/showcase/profile-apps.png" alt="Application & API engineering" width="96"><br><strong>Application & API engineering</strong><br><sub>アプリケーション・API開発</sub><br>Web & APIs / Web・API</td>
<td width="33%" align="center" valign="top"><img src="https://github.com/TM-59/TM-59/releases/download/showcase/profile-systems.png" alt="Systems & performance" width="96"><br><strong>Systems & performance</strong><br><sub>システム開発・性能改善</sub><br>Profile & improve / 計測・改善</td>
</tr>
</table>

## Selected engineering work / 主な取り組み

- **Infrastructure:** Terraform · Azure · Cloudflare / 基盤の構築・整合
- **AI & ML:** local RAG · MLflow · Databricks Free Edition / 検索・モデル運用
- **Performance:** profiling & regression checks / 描画・読み込み改善

## Languages & activity / 言語と活動

Updated daily from owned repositories. / 所有リポジトリから毎日更新。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-assets/languages-dark.svg">
  <img src="profile-assets/languages-light.svg" alt="Languages by code size" width="495">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-assets/contrib-3d-dark.svg">
  <img src="profile-assets/contrib-3d-light.svg" alt="3D contribution graph" width="840">
</picture>

## Local document retrieval / ローカル文書検索

Start with scoped evidence, then check the current source. / 範囲を絞って根拠を探し、現在の原文と照合。

```mermaid
flowchart LR
  A["Owned documents / 自分の文書"] --> B["Local embeddings / 端末内で埋め込み"]
  B --> C["Local index / 端末内の索引"]
  Q["Question + scope / 問いと範囲"] --> C
  C --> D["Source file + lines / 根拠のファイルと行"]
  D --> E["Verify current source / 現在の原文を確認"]
```

- **Evaluation:** sqlite-vec / pgvector and bge-m3 / Qwen3 Embedding, compared with the same documents and questions. / 同じ文書・問いでDBとモデルを比較。
- **Operation:** hash-based incremental updates, a daily timer and source freshness checks. / 差分更新・日次実行・原文の更新確認。
- **Privacy:** documents, embeddings and indexes stay on the PC. / 文書・埋め込み・索引はPC内で保持。

## Projects in progress / 進行中のプロジェクト

- Web & APIs / Web・API
- Local AI & OCR / 検索・文字認識
- Training → registry → inference / 学習から推論

## Physics simulators in C / C言語の物理シミュレータ

Interactive models, tested against theory. / 操作して観察、理論と照合。

<table>
<tr>
<td width="33%" valign="top"><a href="https://github.com/TM-59/current-swimmer"><img alt="Fluid dynamics" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-current-swimmer.gif" width="280"></a><br><a href="https://github.com/TM-59/current-swimmer">current-swimmer</a><br><sub>Fluid dynamics / 流体力学</sub></td>
<td width="33%" valign="top"><a href="https://github.com/TM-59/lift-pilot"><img alt="Flight dynamics" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-lift-pilot.gif" width="280"></a><br><a href="https://github.com/TM-59/lift-pilot">lift-pilot</a><br><sub>Flight dynamics / 飛行力学</sub></td>
<td width="33%" valign="top"><a href="https://github.com/TM-59/gravity-well"><img alt="Gravity and orbits" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-gravity-well.gif" width="280"></a><br><a href="https://github.com/TM-59/gravity-well">gravity-well</a><br><sub>Gravity and orbits / 重力・軌道</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/TM-59/relativity-rider"><img alt="Special relativity" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-relativity-rider.gif" width="280"></a><br><a href="https://github.com/TM-59/relativity-rider">relativity-rider</a><br><sub>Special relativity / 特殊相対論</sub></td>
<td width="33%" valign="top"><a href="https://github.com/TM-59/quantum-wave-hopper"><img alt="Quantum mechanics" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-quantum-wave-hopper.gif" width="280"></a><br><a href="https://github.com/TM-59/quantum-wave-hopper">quantum-wave-hopper</a><br><sub>Quantum mechanics / 量子力学</sub></td>
<td width="33%" valign="top"><a href="https://github.com/TM-59/field-ripple"><img alt="Field theory" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-field-ripple.gif" width="280"></a><br><a href="https://github.com/TM-59/field-ripple">field-ripple</a><br><sub>Field theory / 場の理論</sub></td>
</tr>
</table>

## Live products / 公開中のサービス

<table><tr>
<td width="50%" valign="top"><a href="https://math.cloud-tm.com/"><img src="https://github.com/TM-59/TM-59/releases/download/showcase/profile-math.png" alt="Math Practice" width="420"></a><br><strong><a href="https://math.cloud-tm.com/">Math Practice</a></strong> · Guided practice / 問題演習</td>
<td width="50%" valign="top"><a href="https://soraniwa.cloud-tm.com/"><img src="https://github.com/TM-59/TM-59/releases/download/showcase/profile-sound.png" alt="Soraniwa" width="420"></a><br><strong><a href="https://soraniwa.cloud-tm.com/">Soraniwa</a></strong> · Ambient audio / 環境音ミキサー</td>
</tr></table>

<sub>Updated 2026-11-15 04:02 JST</sub>

<details>
<summary>Experience &amp; skills / 経歴とスキル</summary>

<!-- skills:start -->

## Experience / 経歴 — AI agents, local LLMs, machine learning

<sub>個人の開発環境で実際に設計・運用した内容です。企業での職歴ではありません。</sub>

### AI agent development / AIエージェントの開発・運用

- **Multi-agent work queue:** Claude Code, Codex and GitHub Copilot pick tasks from shared work queues. Each task runs in its own git worktree; shared records are written under a file lock; tasks claimed by one agent are skipped by the others; runs blocked by usage limits resume automatically. / 複数のコーディングエージェントが共有の待ち行列から作業を取り、作業ごとに独立した worktree・記録の排他・取り合いの防止・利用上限からの自動再開で運用。
- **Delegation design:** a coordinator splits work into issues small enough for one run, starts up to three agents in parallel, gives each a written brief (acceptance criteria, report format, cleanup checks), then re-verifies their reports against the actual repositories before accepting. / 1回で終わる大きさに分割し、最大3並列で委任。受入条件・報告形式・後片付けを明文化し、報告は実物で検収。
- **Guardrails as code:** commit hooks reject lint-suppression comments; merges require green CI and keep every commit (no squash); daily checks flag pushed branches without pull requests, missing change records and runs over a time cap. / 抑制コメントの拒否、CI合格後のマージ、PRの無いブランチ・記録漏れ・長時間実行の日次検出を仕組みで強制。
- **One source for agent instructions:** instruction files for each agent are generated from a single document, with a drift check that fails when an installed copy differs. / エージェントごとの指示文書を1つの正典から生成し、ずれを検査。

### Local LLMs / ローカルLLMの活用

- **CPU-only serving:** local models on a 32 GB workstation without a GPU, with a request queue that limits loaded models and unloads them when needed. / GPUなしの端末で、読み込むモデル数を制限する順番待ちを付けて運用。
- **Retrieval over owned documents:** embeddings and indexes stay on the PC; two vector stores and two embedding models were compared on the same documents and questions; updates are incremental by content hash. / 端末内の検索。同じ文書・問いでベクトルDBと埋め込みモデルを比較し、差分更新。
- **LLM as an evaluator:** a blind speaker-attribution test (a local model guesses who speaks each anonymised line) measured whether game characters have distinct voices; lines were rewritten until every one of seven seeds scored at least 10 of 12, with two seeds held out until the end. / 名前を伏せた台詞の話者をローカルLLMに当てさせ、人物の口調の書き分けを数値で検証(7つのseedすべてで12問中10以上、うち2つは最後まで未使用で過学習を確認)。

### Machine learning & deep learning / 機械学習・ディープラーニング

- **Open-weight generative models in production assets:** text-to-video (Wan 2.2 TI2V-5B), text-and-reference-to-image (FLUX.2 klein 4B) and music models run on rented notebook GPUs (L4 / A100) within a fixed budget. Licences were checked from the official model cards before use; gated, non-commercial and region-restricted models were excluded. Every clip and image was reviewed as a frame sheet and rejected when hands, faces or physics broke, or when the shot did not read as intended. / 公開重みの生成モデル(動画・画像・音楽)を予算内のクラウドGPUで実行。公式のライセンスを確認し、同意制・商用不可・地域制限のモデルは除外。全出力をコマの一覧で目視し、崩れや意図と違う物は不採用。
- **Model lifecycle:** training, model registry, HTTP serving and drift detection with MLflow, verified on Databricks Free Edition. / MLflowで学習・登録・HTTP推論・ずれ検知を構築し、Databricks Free Editionで検証。
- **Reasoning beyond correlation:** propositions checked with an SMT solver (Z3) for satisfiability, contradiction and entailment, and causal claims labelled as correlation, prediction or intervention, with identification by adjustment sets and Granger tests for prediction. / SMTソルバーで命題の充足・矛盾・含意を検査し、因果の主張を相関・予測・介入に区別して識別。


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
