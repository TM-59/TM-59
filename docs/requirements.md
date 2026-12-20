# Requirements

Each requirement is a contract from [spec.md](spec.md) that an automated test checks on every run.
The tests run outside this repository, because the profile tracks only its Markdown and assets.
Each test declares the requirement it covers, and a trace report lists any requirement without a test, any test without a requirement, and any reference to an unknown requirement.

<sub>spec.md の決まりのうち、毎回の自動試験で確かめる物の一覧。試験はこの repo の外で回り、要件と試験の対応の抜け・孤立・未知の参照を毎回の報告に出す。</sub>

## REQ-allowed-files

Only `README.md`, `skills/**/SKILL.md`, `docs/*.md` and the profile assets are tracked.

## REQ-skills-present

The collection holds at least one skill folder with a `SKILL.md`.

## REQ-skill-front-matter

Every `SKILL.md` starts with YAML front matter whose `name` equals its folder name (lowercase letters, digits and hyphens, 64 characters at most) and whose `description` is non-empty and 1,024 characters at most, followed by a non-empty body (spec section 2).

## REQ-skill-length

Every `SKILL.md` stays at 500 lines or fewer (spec section 2, rule 7).

## REQ-readme-skills-markers

`README.md` has exactly one `<!-- skills:start -->` marker followed by exactly one `<!-- skills:end -->` marker, so the link section can be updated on its own (spec section 6).

## REQ-relative-links

Every relative link in `README.md` and `docs/*.md` points to a file that exists in the repository.

## Verification record

The numbers below come from saved local run records. Values that were not measured are marked as such.

| Date | What | Result |
| --- | --- | --- |
| 2026-12-20 | Unit and trace contracts at `b734397` | 306 test cases, 0 failures; the JUnit set matches the summary; 6 requirements, 0 without a test |
| 2026-12-20 | Before/after comparison, 3 runs each side, `c0bffb3` → `1483059` (profile images only) | pass: 152 → 152 test cases, 0 failures; median runner time 0.265 s → 0.265 s |
| 2026-12-20 | Before/after comparison, 3 runs each side, `c0bffb3` → `b734397` (adds this file) | incomplete: 152 → 153 test cases, 0 failures; the extra case is the link check for the new document, so run times are not compared |

Runner time is the cost of running the checks, not a property of the profile. Coverage is not measured.

<sub>保存した実行の記録の値。単体と trace は 306 件・失敗 0・要件 6 件の抜け 0。変更前後の比較(各 3 回)は、画像だけの変更で 152 → 152 件の合格、この文書を足した変更では文書の試験が 1 件増えるので未判定(秒は比べない)。coverage は未測定。</sub>
