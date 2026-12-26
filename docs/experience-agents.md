# AI agent operations

**Question:** Can several coding agents (Claude Code, Codex, GitHub Copilot) share one backlog of issues without colliding, and what breaks first when they run unattended?

## Design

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

- One line in the queue maps to one issue; the issue body is the acceptance criteria.
- Each task runs in its own worktree, so a shared checkout is never switched mid-task.
- A coordinator splits work small enough for one run, starts at most three agents at once, and checks each report against the repository before accepting it.

## Outcomes by month

Counted from the queue's result log (one line per finished run). "Limit" means the run stopped because the agent's usage limit was reached.

| Month | Codex: done | Codex: limit | Codex: failed | Claude: done |
|---|---:|---:|---:|---:|
| 2026-10 | 30 | 24 | 1,456 | — |
| 2026-11 | 94 | 113 | 46 | 34 |
| 2026-12 (1–13) | 57 | 47 | 3 | 385 |

Claude's "done" counts only tasks recorded in the same log; work done outside the queue is not included.

## What broke, and what changed

| When | Symptom | Cause | Change |
|---|---|---|---|
| 2026-10-26 → 27 | 1,456 failed runs on 48 tasks in two days | After a usage limit, every task was retried every few seconds | Pause the whole queue until the reported reset time (the failures fell to 46 in November and 3 in December) |
| 2026-11 | Lint findings could be silenced with suppression comments | Nothing checked for new suppression comments | A commit hook rejects new suppression comments; a daily report shows counts per repository |
| 2026-12-06 | Twelve finished agents left wait loops running for 4–8 hours | A loop polled for its own command line with `pgrep -f`, so it always matched itself | Wait on the child's own PID instead; reports must show zero leftover processes |
| 2026-12-07, 12-13 | The shared checkout stopped mid-rebase | Two writers appended to the same result log at the same moment | Resolved by keeping both appended lines; an automatic union merge is tracked as a bug |
| 2026-12-13 | Two agents stopped mid-task | The login session expired | Agents keep their state and resume from the same point after re-login |

## What this shows, and what it does not

- The first failure under load was not code quality but **retry policy and shared state**: a single policy bug produced more failed runs in two days than all later months combined.
- Merge gates and hooks catch the same mistakes regardless of which agent made them, which is why rules are enforced in code rather than in instructions alone.
- Instruction length matters: trimming the always-loaded instructions from about 89,000 to 27,000 characters (−70%) kept the needed facts retrievable in 9 of 12 fixed tasks; the other three keep the full text. This is consistent with reports that models use the middle of long contexts poorly (Liu et al., 2023), but it is not a controlled test of that effect.
- Not measured: task quality against a public benchmark such as SWE-bench (Jimenez et al., 2024); here success means the repository's own acceptance checks passed.

## References

- Jimenez, C. E. et al. (2024). *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* ICLR 2024. [arXiv:2310.06770](https://arxiv.org/abs/2310.06770)
- Liu, N. F. et al. (2024). *Lost in the Middle: How Language Models Use Long Contexts.* TACL. [arXiv:2307.03172](https://arxiv.org/abs/2307.03172)
