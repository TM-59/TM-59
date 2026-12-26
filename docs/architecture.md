# Architecture of this profile repository

## 1. Layout

```text
README.md                         profile page shown on github.com/TM-59
docs/
  spec.md                         rules for writing and changing skills
  architecture.md                 this file
  design.md                       palette, parts and motion of the README
profile-assets/
  languages-*.svg, contrib-3d-*.svg   daily images (languages, activity)
  brand/*.svg                     hand-written header, divider, badges and icons
skills/
  languages/<slug>/SKILL.md       one skill per programming language
  tech/<slug>/SKILL.md            one skill per framework, platform or tool
  certs/<slug>/SKILL.md           one skill per certification
```

Besides Markdown, the repository holds only SVG images under `profile-assets/`: the daily language and activity images, and the hand-written design parts described in [design.md](design.md). Photos and demo animations used by the README are attached to a GitHub Release of this repository and referenced by URL, so the git history stays small.

## 2. Two owners of the README

```mermaid
flowchart TB
  G["Generator (local, read-only access to repository statistics)"] -->|replaces| A["README: generated part<br/>capabilities, charts, live products"]
  H["Generator's list of experience rows and skill titles"] -->|draws as cards and chips| B["README: experience and skills<br/>between markers"]
  H -->|add| S["skills/**/SKILL.md<br/>docs/*.md"]
  A --- B
```

- **Generated part (top).** A local generator counts languages and frameworks across repositories and renders the upper part of the README. It publishes counts and technology names only.
- **Experience and skills (bottom).** Everything between `<!-- skills:start -->` and `<!-- skills:end -->` is generated as SVG cards and chips from the generator's list of experience rows and skill titles. Each chip links to its `SKILL.md`; each card's `alt` carries the row's full content. The markers stay so the section can be found by tools.
- **Other files.** The generator never touches `skills/` or `docs/`.

## 3. How a change flows

1. Write one Markdown file on a short-lived branch.
2. Check the file, the commit message and the pull request description for private information (scanner plus reading the diff).
3. Open a pull request containing only that file.
4. Check the pull request diff and description again, confirm the diff is identical to what was reviewed locally, then squash-merge and delete the branch.
5. After a batch of skills is merged, add their titles and paths to the generator's skill list; the next refresh draws their chips.

History is linear and ordinary: no force pushes and no rewritten commits.

## 4. How a skill is loaded

Skills use progressive disclosure:

| Stage | What is read | When |
|---|---|---|
| Discovery | `name` and `description` from the front matter | Always, for every installed skill |
| Activation | The `SKILL.md` body | When the task matches the description |
| Detail | Linked files, if any | Only when the body points to them |

That is why descriptions name concrete tasks and trigger words, and why bodies stay short and practical.

## 5. Guards

| Risk | Guard |
|---|---|
| Private names, hosts, paths, identifiers or credentials in public text | Local scanner on every file, commit message and pull request description, run before commit and before merge |
| Unexpected files entering the repository | The generator refuses to publish when the tree contains files outside `README.md`, `docs/*.md`, `skills/<category>/<slug>/SKILL.md` and the named SVG files under `profile-assets/` |
| README and data drifting apart | The whole README is generated from one set of values; the generator changes it only through a pull request |
| Stale facts (versions, fees, exam rules) | Skills link to the official source instead of copying changeable details |
