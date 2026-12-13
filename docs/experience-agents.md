# AI agent operations / AIエージェントの運用

**Question / 問い:** Can several coding agents (Claude Code, Codex, GitHub Copilot) share one backlog of issues without colliding, and what breaks first when they run unattended?
複数のコーディングエージェントが1つの作業の山を衝突なく回せるか。無人で回すと、何が最初に壊れるか。

## Design / 設計

```mermaid
flowchart LR
  Q["Shared queue<br/>1 line = 1 issue"] --> P{"Picker<br/>claimed? limited? same repo busy?"}
  P -->|free| W["Isolated git worktree<br/>per task"]
  W --> PR["Branch → PR → CI"]
  PR -->|green| M["Merge commit<br/>(no squash)"]
  M --> R["Result line appended<br/>under a file lock"]
  P -->|usage limit| S["Whole queue paused<br/>until reset time"]
  C["Coordinator<br/>(splits, briefs, re-verifies)"] -.-> Q
  R -.-> C
```

- One line in the queue maps to one issue; the issue body is the acceptance criteria. / 待ち行列の1行が1つの Issue で、受入条件は Issue の本文。
- Each task runs in its own worktree, so a shared checkout is never switched mid-task. / 作業ごとに独立した worktree。共有の作業コピーのブランチは切り替えない。
- A coordinator splits work small enough for one run, starts at most three agents at once, and checks each report against the repository before accepting it. / 取りまとめ役が1回で終わる大きさに分け、同時に最大3つを委任し、報告を実物で検収する。

## Outcomes by month / 月ごとの結果

Counted from the queue's result log (one line per finished run). "Limit" means the run stopped because the agent's usage limit was reached.
待ち行列の結果の記録(終わった回ごとに1行)から数えた。「上限」はエージェントの利用上限で止まった回。

| Month / 月 | Codex: done | Codex: limit | Codex: failed | Claude: done |
|---|---:|---:|---:|---:|
| 2026-10 | 30 | 24 | 1,456 | — |
| 2026-11 | 94 | 113 | 46 | 34 |
| 2026-12 (1–13) | 57 | 47 | 3 | 385 |

Claude's "done" counts only tasks recorded in the same log; work done outside the queue is not included.
Claude の「完了」は同じ記録に載せた作業だけを数え、待ち行列の外の作業は含めない。

## What broke, and what changed / 壊れたことと直したこと

| When / 時期 | Symptom / 症状 | Cause / 原因 | Change / 直し |
|---|---|---|---|
| 2026-10-26 → 27 | 1,456 failed runs on 48 tasks in two days / 2日で48件の作業が1,456回失敗 | After a usage limit, every task was retried every few seconds / 利用上限の後も、全件を数秒おきに再試行していた | Pause the whole queue until the reported reset time (the failures fell to 46 in November and 3 in December) / 解除時刻まで待ち行列全体を止める |
| 2026-11 | Lint findings could be silenced with suppression comments / 抑制コメントで検査を通せる状態だった | Nothing checked for new suppression comments / 新しい抑制コメントを検査していなかった | A commit hook rejects new suppression comments; a daily report shows counts per repository / commit 時に拒否し、日次で件数を出す |
| 2026-12-06 | Twelve finished agents left wait loops running for 4–8 hours / 終わった担当の待ちのループが12本、4〜8時間残った | A loop polled for its own command line with `pgrep -f`, so it always matched itself / ループが自分自身の命令行に当たっていた | Wait on the child's own PID instead; reports must show zero leftover processes / 起動した処理のPIDで待ち、報告で残り0を確かめる |
| 2026-12-07, 12-13 | The shared checkout stopped mid-rebase / 共有の作業コピーが rebase の途中で止まった | Two writers appended to the same result log at the same moment / 同じ記録に同時に追記した | Resolved by keeping both appended lines; an automatic union merge is tracked as a bug / 両方の行を残して解いた。自動化は不具合として追跡中 |
| 2026-12-13 | Two agents stopped mid-task / 2つの担当が途中で止まった | The login session expired / ログインの期限切れ | Agents keep their state and resume from the same point after re-login / 状態を保ち、再ログイン後に同じ所から再開 |

## What this shows, and what it does not / 示せることと示せないこと

- The first failure under load was not code quality but **retry policy and shared state**: a single policy bug produced more failed runs in two days than all later months combined. / 負荷で最初に壊れたのはコードの質ではなく、再試行の方針と共有の状態だった。
- Merge gates and hooks catch the same mistakes regardless of which agent made them, which is why rules are enforced in code rather than in instructions alone. / 決まりを指示文だけでなく仕組みで強制するのは、どのエージェントの誤りも同じ所で止まるから。
- Instruction length matters: trimming the always-loaded instructions from about 89,000 to 27,000 characters (−70%) kept the needed facts retrievable in 9 of 12 fixed tasks; the other three keep the full text. This is consistent with reports that models use the middle of long contexts poorly (Liu et al., 2023), but it is not a controlled test of that effect. / 常に読む指示文を約70%削り、固定12課題中9件で必要な事実を検索で回収できた。長い文脈の中ほどが使われにくいという報告と矛盾しないが、その効果の対照実験ではない。
- Not measured: task quality against a public benchmark such as SWE-bench (Jimenez et al., 2024); here success means the repository's own acceptance checks passed. / 公開ベンチマークでの質は未測定。ここでの成功は各リポジトリの受入検査に通ったこと。

## References / 参考文献

- Jimenez, C. E. et al. (2024). *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* ICLR 2024. [arXiv:2310.06770](https://arxiv.org/abs/2310.06770)
- Liu, N. F. et al. (2024). *Lost in the Middle: How Language Models Use Long Contexts.* TACL. [arXiv:2307.03172](https://arxiv.org/abs/2307.03172)
