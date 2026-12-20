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
