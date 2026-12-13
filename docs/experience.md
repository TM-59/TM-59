# Experience case studies / 経歴の事例

Three case studies behind the "Experience" section of the profile README. Each one states the question, the method, the measured result (tables), what failed and what was changed, and the limits of the claim.
プロフィールの「Experience」の根拠となる 3 つの事例。それぞれ、問い・方法・測った結果(表)・失敗と直したこと・主張の限界を書く。

| Case study / 事例 | Question / 問い | Main evidence / 主な根拠 |
|---|---|---|
| [AI agent operations](experience-agents.md) / AIエージェントの運用 | Can several coding agents share one backlog without collisions, and what breaks first? / 複数のエージェントが1つの作業の山を衝突なく回せるか、何が最初に壊れるか | Monthly run outcomes, incident timeline / 月ごとの実行結果、障害の時系列 |
| [Local LLMs and retrieval](experience-local-llm.md) / ローカルLLMと検索 | Does a retrieval change help on unseen questions, under a pre-registered test? / 検索の改良は、事前登録した検定で未見の問いにも効くか | Pre-registered evaluation (57 new pairs, Holm-corrected) / 事前登録の評価 |
| [Generative and classical ML](experience-ml.md) / 生成モデルと機械学習 | Can open-weight video models reach film-like shots under licence and budget limits? / 公開重みの動画モデルで、ライセンスと予算の制約のもと映画的な絵に届くか | Acceptance rate per round, failure taxonomy, MLflow runs / 回ごとの採用率、失敗の分類、MLflowの実行 |

## How the evidence was handled / 根拠の扱い

- **Measured, not estimated.** Every number comes from a saved run record (JSON, logs or review notes). Where a value was not measured, the page says "not measured". / 数値はすべて保存した実行の記録から。測っていない値は「未測定」と書く。
- **Personal environment.** These are projects in my own development environment, not employment history. / 個人の開発環境での取り組みで、企業での職歴ではない。
- **Private sources stay private.** Repository names, prompts and document contents of private projects are not reproduced; only counts and outcomes are. / 非公開の作業の名前・指示文・文書の中身は載せず、件数と結果だけを載せる。
- **Limits are part of the result.** Small samples and untested alternatives are stated next to the numbers they qualify. / 標本の小ささや未検証の代案は、その数値の隣に書く。
